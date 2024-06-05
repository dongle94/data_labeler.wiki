## Introduction
- MariaDB 10.11

## 네이밍 규칙
- 데이터베이스 스키마
  - 영어 대문자로 작성
  - Alias 와 동일하게 작성하되 8자리를 넘기지 않는다.
    - `ex: BANKDB, AIDS`
- 테이블
  - 테이블 명은 소문자로 작성
  - 최대 3단어까지의 조합으로 구성
  - 단어와 단어 사이에는 '_'(언더스코어)를 사용
  - 한 단어는 최대 8자리까지 사용
  - 시스템 구분 + 모듈 구분 으로 네이밍
    - 예: 강의 관리 테이블: MASTER_CLASS
- 컬럼 명
  - 논리명으로 명사 및 명사+형용사 정도만 사용
  - 최대 12자 이내 권장
  - 단어 사이는 '_' 사용
  - 한 단어는 8자 이내 권장
  - 컬럼 명은 약어의 조합으로 구성
  - 테이블과 비슷하게 컬럼의 속성을 알려주는 접미사를 붙여 사용
    - 예: _CD -> CODE, _NM -> NAME, _NO - NAME, _ID -> ID, _DT -> DATE, _YMD -> YYYYMMDD, _ST -> STATE, _FL -> FLAG, _ORD -> ORDER, _CNT -> COUNT, _AMT -> AMOUNT
  - 순서는 일반적으로 의미는 없으나 관리를 위해 Primary Key가 우선
  - 그 뒤에 NOT NULL 컬럼이 우선
  - NULL 컬럼의 경우 Fixed Length 컬럼이 우선
- Primary Key Name
  - 테이블 이름 뒤에 '_id'를 붙여 작성
- Foreign Key
  - 참조된 테이블 이름과 필드의 조합으로 작성
- Column
  - 데이터 타입을 이름에 넣지 않는다.
  - 단어의 조합으로 구성하되 단어 사이는 '_'로 구분한다.
- Common
  - 단수형으로 작성한다. 복수형은 혼동의 위험성이 많다.


## Components
- DATABASE NAME: ANNODATA
- dataset
  | 컬럼명      | 데이터 타입        | 크기 | 기본 값  | 설명 |
  |------------|-------------------|----|---------|-----|
  | dataset_id | int               |    |AUTO INCR|데이터셋 PK|
  | name       | string(varchar)   | 50 |NOT NULL |데이터셋 이름|
  | data_type  | tinyint           |    |0        |0: 이미지 데이터, 1: 통계 데이터(비 이미지)|
  | data_desc  | string(varchar)   |1000|NULL     |데이터 셋 설명|

- label_field
  |  컬럼명         | 데이터 타입        | 크기 | 기본 값  | 설명 |
  |----------------|-------------------|----|---------|-----|
  | data_label_id  | int               |    |AUTO INCR|라벨 필드 PK| 
  | name           | string(varchar)   |50  |NULL     |라벨 필드 이름|
  | dataset_id     | int               |    |FK       |어떤 데이터 셋인지 FK|
  | subject        | tinyint           |    |0        |0: 박스 별, 1: 이미지 별| 
  | type           | tinyint           |    |0        |0: 박스형(Object-detection), 1:문자형(String-Caption) 2: 정수형(classification)|
  | duplicatable   | bool(tinyint(1)   |    |0        |라벨을 중복으로 가질 수 있는 여부 0: False, 1: True, type이 1이면 무조건 불가(0)|
  | detail         | string(varchar)   |400 |NULL     |박스형, 정수형에 대한 클래스 정보가 적힘. 예시: `{0:person, 1:dog, 2:cat}`, 문자형은 없음|

- image_data
  |  컬럼명         | 데이터 타입        | 크기 | 기본 값  | 설명 |
  |----------------|-------------------|----|---------|-----|
  | image_data_id  | int               |    |AUTO INCR|이미지 데이터 인덱스|
  | dataset_id     | int               |    |FK       |어떤 데이터 셋인지 FK|
  | filename       | string(varchar)   |50  |NOT NULL |import 당시에 해당 파일의 basename 저장| 
  | image_fid      | string(varchar)   |20  |NOT NULL |seaweedfs의 fid 기입| 
  | image_url      | string(varchar)   |200 |NOT NULL |AWS S3 혹은 seaweedfs 등의 서버에 저장된 경로, url 자체로 가져올수 있는 permenant 한 경로|
  | width          | int               |    |NOT NULL |이미지 너비|
  | height         | int               |    |NOT NULL |이미지 높이|

- label_data
  |  컬럼명         | 데이터 타입        | 크기 | 기본 값  | 설명 |
  |----------------|-------------------|----|---------|-----|
  | label_data_id  | int               |    |AUTO INCR|라벨데이터 인덱스|
  | image_data_id  | int               |    |FK       |어떤 이미지인지 FK|
  | label_field_id | int               |    |FK       |어떤 라벨 필드 인지 FK, 이를 통해 필드의 이름과 유형을 가져올 수 있음|
  | ref_box_id     | int               |    |NULL     |박스 별 - 문자형, 정수형이 참조하는 박스 라벨 아이디 | 
  | is_box         | bool(tinyint(1)   |    |0        | 0: False, 1: True, 박스 별-박스형 만 1의 값을 가짐|
  | coord          | string(varchar)   |100 |NULL     |박스 별 - 박스 형 만 해당 값을 가짐|
  | cls            | tinyint           |    |NULL     |이미지 별 - 정수 형, 박스 별 - 박스 형, 정수 형 만 해당 값을 가짐|
  | caption        | string(varchar)   |500 |NULL     |이미지 별- 문자 형, 박스 별 - 문자 형 만 해당 값을 가짐|
 
- 라벨 예시 
  ```
  {
    'image_field0': 0(정수형),
    'image_field1': "이미지 설명'(스트링),
    'box0': {
      'coord': [0.1, 0.2, 0.6, 0.7],
      'cls': 2(정수),
      'priority': 1(정수), 
      'box_field0': "박스0 설명"(스트링),
      'box_field1': [0, 2](정수형-중복)
    }
  }
  ```

## Detail for data label
- 이미지 별
  - 커스텀 캡션(caption): 이미지에 대한 문자열 설명
  - 커스텀 분류 필드("필드명"): 정수형, 0 부터 시작하는 해당 클래스 정수
    - 중복이 가능하다면 리스트로 제공
- 박스 별
  - 박스좌표(coord): 상대좌표 방식으로 xyxy(좌상단-우하단)
  - 클래스(cls): 정수형
  - 우선순위(priority): 데이터 라벨러 도구에 그려질 순서, 0부터 시작
  - 커스텀 캡션(caption): 이미지 중 해당 바운딩 박스에 대한 문자열 설명
  - 커스텀 분류 필드("필드명"): 정수형, 0 부터 시작하는 해당 클래스 정수
    - 중복이 가능하다면 리스트로 제공