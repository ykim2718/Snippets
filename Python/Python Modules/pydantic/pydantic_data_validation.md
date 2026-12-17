# Pydantic Data Validation
Rev. 9 | Created: 2026-12-13 | Updated: 2026-12-16 KST | 기준: pydantic v2 (검증 버전 2.14.1)

## Contents
1. [Purpose](#1-purpose)
2. [Summary](#2-summary)
3. [Principle](#3-principle)
   - 3.1 [타입 힌트의 한계](#31-타입-힌트의-한계)
   - 3.2 [검증과 변환](#32-검증과-변환)
   - 3.3 [규칙 추가](#33-규칙-추가)
   - 3.4 [기본 설정의 빈틈](#34-기본-설정의-빈틈)
   - 3.5 [pydantic vs dataclass](#35-pydantic-vs-dataclass)
4. [업무 활용](#4-업무-활용)
   - 4.1 [웹 API 요청 (FastAPI)](#41-웹-api-요청-fastapi)
   - 4.2 [분석·학습 config 검증](#42-분석학습-config-검증)
   - 4.3 [결과물 저장·읽기](#43-결과물-저장읽기)
5. [Further Work](#5-further-work)
- [References](#references)
- [Appendix A. Terminology](#appendix-a-terminology)
- [Appendix B. v1 → v2 문법](#appendix-b-v1--v2-문법)

## 1. Purpose

- **Problem Statement**: Python 타입 힌트는 런타임에 강제되지 않는다. API 요청·file·DB·config 등 외부 입력에 잘못된 값이 섞여도 생성 시점에는 통과하고, 이후 사용 지점에서 원인 추적이 어려운 에러나 무증상 오답으로 나타난다.
- **Goal**: pydantic의 검증·변환 동작을 최소 예제로 보이고, 분석·모델링 업무의 적용 지점을 정리한다.
- **Non-Goal**: `Field`·`ConfigDict` 세부 옵션(원리 설명에 필요한 것만 다룸), FastAPI 라우팅·인증, pydantic-settings, 커스텀 타입·serializer.

## 2. Summary

| 항목 | 내용 |
|---|---|
| 정의 | 타입 힌트로 선언한 schema를 **객체 생성 시점에 런타임 검사**하는 라이브러리. 엔진(`pydantic-core`)은 Rust |
| 검증 | 타입·제약 위반 시 `ValidationError`. 필드 위치·입력값·원인을 모든 위반에 대해 한 번에 보고 |
| 변환 | lax mode에서 타입별 변환표에 따라 자동 변환 (`"30"`→`30` 허용, `25.5`→int·`123`→str 거부) |
| 직렬화 | 객체 ↔ dict / JSON |
| 한계 | 기본값으로는 생성 후 대입·미정의 필드를 검사하지 않음 → `model_config`로 차단 |
| 적용 범위 | 외부 경계를 넘는 데이터(API 요청, config, 결과물 파일). 대용량 DataFrame row 검사는 pandera |

## 3. Principle

### 3.1 타입 힌트의 한계

```python
from dataclasses import dataclass


@dataclass
class User:
    name: str
    age: int


u = User(name="kim", age="30")   # 통과
u.age + 1                        # TypeError  ← 원인 지점과 에러 지점이 다름
u.age * 2                        # '3030'     ← 에러 없이 오답
```

### 3.2 검증과 변환

`BaseModel` 상속 + 필드 타입 힌트로 모델을 정의한다. 3.2절 예제는 아래 `User`를 쓴다.

```python
from pydantic import BaseModel


class User(BaseModel):
    name: str
    age: int
```

#### 3.2.1 변환 규칙

변환 여부는 "손실 여부"가 아니라 **타입 쌍별 변환표(Conversion Table)** 로 정해진다.

| 입력 | 결과 | 사유 (type) |
|---|---|---|
| `age=30` | OK → `30` | |
| `age="30"` | OK → `30` | str → int 파싱 허용 |
| `age=25.0` | OK → `25` | 소수부 0인 float 허용 |
| `age="abc"` | 에러 | `int_parsing` |
| `age=25.5` | 에러 | `int_from_float` |
| `name=123` | 에러 | `string_type` (int → str은 무손실이어도 lax mode에서 거부) |
| `name` 누락 | 에러 | `missing` (기본값 없는 필드는 필수) |

```python
type(User(name="lee", age="30").age)   # <class 'int'>
```

#### 3.2.2 에러 보고

첫 에러에서 멈추지 않고 전부 수집한다. 필드명·`input_value`·`type`이 함께 나온다.

```text
>>> User(name=123, age="abc")
2 validation errors for User
name
  Input should be a valid string [type=string_type, input_value=123, input_type=int]
age
  Input should be a valid integer, unable to parse string as an integer [type=int_parsing, input_value='abc', input_type=str]
```

※ 실제 출력의 `For further information visit ...` 줄은 생략.

#### 3.2.3 중첩 모델·list

중첩 모델·컨테이너 내부까지 재귀 검사하며, dict는 하위 모델로 변환한다.

```python
class Sample(BaseModel):
    sample_id: str
    values: list[float]


class Dataset(BaseModel):
    name: str
    samples: list[Sample]


Dataset(name="d1", samples=[{"sample_id": "s1", "values": ["1.5", 2]}])
# OK → samples=[Sample(sample_id='s1', values=[1.5, 2.0])]

Dataset(name="d1", samples=[
    {"sample_id": "s1", "values": [1.0, 2.0]},
    {"sample_id": "s2", "values": [1.0, "x"]},
])
```

```text
1 validation error for Dataset
samples.1.values.1
  Input should be a valid number, unable to parse string as a number [type=float_parsing, input_value='x', input_type=str]
```

- `samples.1.values.1`: 0-based 경로 (두 번째 sample의 두 번째 value).

### 3.3 규칙 추가

| 수단 | 범위 | 용도 |
|---|---|---|
| `Field(...)` | 필드 1개, 선언형 | 범위·길이 |
| `field_validator` | 필드 1개, 함수 | 커스텀 검사·정규화 |
| `model_validator` | 필드 N개, 함수 | 필드 간 관계 |

#### 3.3.1 Field 제약

```python
from pydantic import BaseModel, Field


class User(BaseModel):
    name: str = Field(min_length=1)
    age: int = Field(gt=0)
    email: str | None = None


User(name="kim", age=25)    # OK → email=None
User(name="kim", age=-1)    # 에러: greater_than
User(name="", age=25)       # 에러: string_too_short
```

- 수치: `gt`·`ge`·`lt`·`le` / 길이(str·list): `min_length`·`max_length`
- `str | None`은 None 허용만 의미. 생략 가능하려면 기본값(`= None`) 필요.

#### 3.3.2 field_validator

반환값이 필드 값으로 저장되므로 정규화에도 쓴다. 기본 mode는 `"after"`(타입 검사 후 실행).

```python
from pydantic import BaseModel, field_validator


class User(BaseModel):
    name: str

    @field_validator("name")
    @classmethod
    def strip_name(cls, v: str) -> str:
        v = v.strip()
        if not v:
            raise ValueError("name must not be empty")
        return v


User(name="  kim ")   # OK → name='kim'
User(name="   ")      # 에러: Value error, name must not be empty
```

#### 3.3.3 model_validator

```python
from pydantic import BaseModel, model_validator


class Range(BaseModel):
    start: int
    end: int

    @model_validator(mode="after")
    def check_order(self):
        if self.start >= self.end:
            raise ValueError("start must be less than end")
        return self


Range(start=1, end=3)   # OK
Range(start=5, end=3)   # 에러: Value error, start must be less than end
```

- `mode="after"`: 필드 검사·변환 완료 후 실행 → `self.start`는 int 보장. 필드 검사 실패 시 실행되지 않음.

### 3.4 기본 설정의 빈틈

| 빈틈 | 기본 동작 | 차단 옵션 | 에러 type |
|---|---|---|---|
| 생성 후 대입 | 검사 없음 | `validate_assignment=True` | `int_parsing` 등 |
| 미정의 필드 | 조용히 무시 (`extra="ignore"`) | `extra="forbid"` | `extra_forbidden` |

```python
from pydantic import BaseModel, ConfigDict


class User(BaseModel):
    name: str
    age: int


u = User(name="kim", age=25)
u.age = "abc"                    # 통과 ← 빈틈 1


class TrainConfig(BaseModel):
    lr: float = 0.01


TrainConfig(learning_rate=0.1)   # 통과, lr=0.01 ← 빈틈 2 (오타가 기본값으로 덮임)


class SafeUser(BaseModel):
    model_config = ConfigDict(validate_assignment=True, extra="forbid")
    name: str
    age: int


s = SafeUser(name="kim", age=25)
s.age = "abc"                              # 에러: int_parsing
SafeUser(name="kim", age=25, agee=1)       # 에러: extra_forbidden
```

### 3.5 pydantic vs dataclass

경쟁이 아닌 역할 분담: 경계에서 pydantic으로 검사, 내부 로직은 dataclass.

| | pydantic `BaseModel` | `dataclass` |
|---|---|---|
| 런타임 타입 검사 | 있음 (생성 시점) | 없음 |
| 자동 변환 | 있음 | 없음 |
| dict / JSON | `model_dump`·`model_validate`·`*_json` | `asdict()` (역방향·JSON 없음) |
| 설치 | 별도 패키지 | 표준 라이브러리 |
| 생성 비용 | 검사 비용 발생 (Rust 엔진이라도 0은 아님) | 거의 없음 |

| 데이터 | 도구 |
|---|---|
| 외부 입력 (API·config·file) | pydantic |
| 내부 전용 객체 | dataclass |
| 수십만 row DataFrame | pandera (객체 단위 검사 비용 회피) |

## 4. 업무 활용

### 4.1 웹 API 요청 (FastAPI)

함수 인자를 pydantic 모델로 선언하면 요청 body를 자동 검사한다.

```python
# pip install fastapi uvicorn
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()


class User(BaseModel):
    name: str
    age: int = Field(gt=0)


@app.post("/users")
def create_user(user: User):
    return {"id": 1, **user.model_dump()}
```

| 요청 body | 응답 |
|---|---|
| `{"name": "kim", "age": "25"}` | `200` `{"id": 1, "name": "kim", "age": 25}` |
| `{"name": "kim", "age": -1}` | `422` (함수 미실행) |

```json
{"detail": [{"type": "greater_than", "loc": ["body", "age"],
             "msg": "Input should be greater than 0", "input": -1, "ctx": {"gt": 0}}]}
```

- `uvicorn main:app --reload` 실행 시 `/docs`에 모델 기반 OpenAPI 문서 자동 생성.

### 4.2 분석·학습 config 검증

YAML/CLI 설정을 실험 시작 전에 검사해 장시간 실행 후 발견되는 설정 오류를 차단한다.

```python
from typing import Literal

import yaml
from pydantic import BaseModel, ConfigDict, Field


class TrainConfig(BaseModel):
    model_config = ConfigDict(extra="forbid")

    model_name: Literal["gam", "mars", "svr"]
    n_splits: int = Field(ge=2)
    lr: float = Field(gt=0, lt=1)
    features: list[str] = Field(min_length=1)


with open("train.yaml") as f:
    cfg = TrainConfig.model_validate(yaml.safe_load(f))
```

```yaml
# train.yaml (잘못된 예)
model_name: svm          # 허용 목록 밖
n_splits: 1              # ge=2 위반
learning_rate: 0.01      # lr 오타 → lr 누락 + 미정의 필드, 2건
features: []             # min_length=1 위반
```

```text
5 validation errors for TrainConfig
model_name
  Input should be 'gam', 'mars' or 'svr' [type=literal_error, input_value='svm', input_type=str]
n_splits
  Input should be greater than or equal to 2 [type=greater_than_equal, input_value=1, input_type=int]
lr
  Field required [type=missing, ...]
features
  List should have at least 1 item after validation, not 0 [type=too_short, input_value=[], input_type=list]
learning_rate
  Extra inputs are not permitted [type=extra_forbidden, input_value=0.01, input_type=float]
```

### 4.3 결과물 저장·읽기

결과를 JSON으로 저장하고, 다음 단계에서 같은 모델로 읽어 검사한다.

```python
from datetime import datetime
from pathlib import Path

from pydantic import BaseModel


class Metrics(BaseModel):
    rmse: float
    r2: float


class PredictionResult(BaseModel):
    model_name: str
    created_at: datetime
    metrics: Metrics
    y_pred: list[float]


result = PredictionResult(
    model_name="gam",
    created_at=datetime.now(),
    metrics={"rmse": 0.12, "r2": 0.91},
    y_pred=[1.2, 1.5, 1.7],
)

Path("result.json").write_text(result.model_dump_json(indent=2))              # 객체 → JSON
loaded = PredictionResult.model_validate_json(Path("result.json").read_text())  # JSON → 객체 (검사)
loaded == result            # True
type(loaded.created_at)     # <class 'datetime.datetime'>
```

| 메서드 | 방향 |
|---|---|
| `model_validate(dict)` | dict → 객체 |
| `model_validate_json(str)` | JSON 문자열 → 객체 |
| `model_dump()` | 객체 → dict |
| `model_dump_json()` | 객체 → JSON 문자열 |

파일이 수기 수정으로 손상되면 읽기 시점에 검출된다.

```text
1 validation error for PredictionResult
metrics.rmse
  Input should be a valid number, unable to parse string as a number [type=float_parsing, input_value='N/A', input_type=str]
```

## 5. Further Work

| 주제 | 내용 |
|---|---|
| `ConfigDict(strict=True)` | 자동 변환 금지, 타입 정확 일치만 통과 |
| `@validate_call` | 일반 함수 인자 검사 |
| pydantic-settings | `BaseSettings`로 환경 변수·`.env` 검사 (별도 패키지) |
| pandera | DataFrame 검사 도구와 pydantic 비교 |

## References

- pydantic 문서: https://docs.pydantic.dev/latest/
- pydantic Models: https://docs.pydantic.dev/latest/concepts/models/
- pydantic Conversion Table: https://docs.pydantic.dev/latest/concepts/conversion_table/
- pydantic Validators: https://docs.pydantic.dev/latest/concepts/validators/
- pydantic Configuration: https://docs.pydantic.dev/latest/concepts/config/
- pydantic Migration Guide: https://docs.pydantic.dev/latest/migration/
- FastAPI Request Body: https://fastapi.tiangolo.com/tutorial/body/
- PEP 484 – Type Hints: https://peps.python.org/pep-0484/

---

## Appendix A. Terminology

| 용어 | 뜻 |
|---|---|
| type hint | 변수·인자·반환값의 기대 타입 표기. 런타임 강제 없음 |
| BaseModel | pydantic 모델의 기반 클래스 |
| validation | 입력값의 타입·제약 충족 여부 검사 |
| coercion | 변환표에 따른 필드 타입으로의 자동 변환 |
| lax / strict mode | 변환 허용(기본) / 타입 정확 일치 요구 |
| serialization | 객체 → dict / JSON |
| ValidationError | 검사 실패 예외. 위치·입력값·원인 포함 |
| Field | 필드 제약·기본값 지정 함수 |
| field_validator | 단일 필드 커스텀 검사·정규화 decorator |
| model_validator | 필드 간 관계 검사 decorator |
| model_config / ConfigDict | 모델 단위 검사 설정 |
| Literal | 지정 값 집합만 허용하는 타입 |

## Appendix B. v1 → v2 문법

| v1 | v2 |
|---|---|
| `.dict()` | `.model_dump()` |
| `.json()` | `.model_dump_json()` |
| `Model.parse_obj(d)` | `Model.model_validate(d)` |
| `Model.parse_raw(s)` | `Model.model_validate_json(s)` |
| `@validator` | `@field_validator` |
| `@root_validator` | `@model_validator` |
| `class Config:` | `model_config = ConfigDict(...)` |
| `pydantic.BaseSettings` | `pydantic_settings.BaseSettings` |

- v1 API 일부는 v2에서 deprecated 경고와 함께 동작. 신규 코드는 v2 문법.
