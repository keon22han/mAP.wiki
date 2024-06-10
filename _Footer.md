# ** Notation Rule **
 
Vision과 Handler 간의 통신은 UDP 표준 프로토콜을 사용하며, 모든 패킷은 첫 body의 시작부터 4바이트씩 끊어 읽는다.
문서의 편의상 각각의 값을 잘 표현하는 이름으로 Key를 부여한다. 패킷에서 실제로 Key에 해당하는 이름을 부여 받지는 않는다.

모든 `request-response` 구조를 따르는 통신 관련 문서는 아래 규약에 따라 문서를 작성한다.

## 작업 이름

이 위치에 해당 작업이 수행해야하는 기능을 서술한다.

Path:
```Text
Key=Value; Key=Value; Key=Value;
```

특정 작업으로의 분기를 위해 일반적인 API의 Path 표현 방식이 아닌, 작업 분기를 기준으로 작업자가 이해할 수 있도록 위 문법에 맞추어 명시한다.
분기 조건이 한개 이상인 경우, 하나의 조건은 `;`로 구분한다.
모든 분기 조건은 모두 AND로 처리한다. 만약 OR로 처리되어야 하는 분기되어야 하는 특수한 경우라면 아래와 같이 표기한다.

Path:
```Text 
Key=Value; (Key = Value | Key = Value);
```

### Request Table

| 패킷 내 필드명                         | 필드 값(모두 4byte단위) | 필드 값 추가 설명 | 검사에 해당되는 필드 설명                    | 필드 정보 |
|----------------------------------|-----------------------|------------|-----------------------------------|------|
| `1` Key1 Name | OO OO OO OO           | 필드 값에 대한 추가 설명 | [Description](#request-key1-name-type) | [참고] |
| `2` Key2 Name | OO OO OO OO           | 필드 값에 대한 추가 설명 | [Description](#request-key2-name) | [참고] |
| `3` Key3 Name | OO OO OO OO           | 필드 값에 대한 추가 설명 | [Description](#request-key3-name) | [참고] |


### Response Table

| 패킷 내 필드명                         | 필드 값(모두 4byte단위) | 필드 값 추가 설명 | 검사에 해당되는 필드 설명                     | 필드 정보 |
|----------------------------------|------------------|------------|------------------------------------|------|
| `1` Key1 Name | OO OO OO OO      | 필드 값에 대한 추가 설명 | [Description](#response-key1-name) | [참고] |
| `2` Key2 Name | OO OO OO OO      | 필드 값에 대한 추가 설명 | [Description](#response-key2-name) | [참고] |
| `3` Key3 Name | OO OO OO OO      | 필드 값에 대한 추가 설명 | [Description](#response-key3-name) | [참고] |


### Request

Describe what each values is used for:

#### Key1 Name (type)
<!-- {#request-key1-name-type} -->
Value1 Description

#### Key2 Name (type) {id="request-key2-name"}
Value2 Description

#### Key3 Name (type) {id="request-key3-name"}
Value3 Description

### Response


#### Key1 Name (type) {id="response-key1-name"}
Value1 Description

#### Key2 Name (type) {id="response-key2-name"}
Value2 Description

#### Key3 Name (type) {id="response-key3-name"}
Value3 Description

<seealso>
    <!--Provide links to related how-to guides, overviews, and tutorials.-->
</seealso>