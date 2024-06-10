# X2 Tray Transfer 3-Point Calibration Inspection

## X2 Tray Transfer 3-Point Calibration Inspection {id="x2-traytransfer-3point-calibration-inspection"}

<procedure title="Handler-Vision간의 통신" id="handler-vision-comm">
    <step>
        <p>Handler PC가 비전의 다음 동작을 위해 적절한 위치로 카메라를 이동시킨다.</p>
    </step>
    <step>
        <p>Handler PC가 Vision PC로 올바른 카메라 위치에서, 특정 작업(검사, 캘리브레이션 등)을 요청한다.</p>
    </step>
    <step>
        <p>Vision PC는 Handler PC의 요청을 파싱하여 올바른 작업으로 분기 한다.</p>
    </step>
    <step>
        <p>Vision PC는 카메라에서 영상을 획득 후, 요청된 작업을 수행하고 Handler PC에게 반환한다.</p>
    </step>
</procedure>

주어진 `Camera Id`에서 검사 대상의 영상을 획득한 후, X2 Tray Transfer 3-Point Calibration 검사를 수행한다.

Path:

``` Text
Cam Id=0x05; Inspection Type=0x20;
```

### Request Table {id="request-table"}
| 필드명                                    | 필드 값 (모두 4byte단위) | 필드 값 추가 설명                                                             | 검사에 해당되는 필드 설명                | 필드 정보                    |
|----------------------------------------|-------------------|------------------------------------------------------------------------|-------------------------------|--------------------------|
| <shortcut>1</shortcut> Prefix          | FF FF FF FF       | 모든 검사 packet의 Prefix값 <br/> [0xffffffff 로 고정]                          | [참고](#prefix)         | [참고](Prefix.md)          |
| <shortcut>2</shortcut> Data Length     | 20 00 00 00       | Request Packet 에 담겨오는 필드의 갯수 = 8개, 각 필드는 4바이트로 총 32 바이트 수신             | [참고](#request-datalength)     | [참고](Data-Length.md)     |
| <shortcut>3</shortcut> Common Header   | 01 00 01 00       | 패킷의 역할 <br/> ['검사 요청' = 0x010001]                                      | [참고](#request-commonheader)   | [참고](Common-Header.md)   |
| <shortcut>4</shortcut> Camera ID       | 05 00 00 00       | 카메라 ID 값 <br/> ['X2 Setting Camera' = 0x05 = 5]                        | [참고](#request-cameraid)       | [참고](Camera-ID.md)       |
| <shortcut>5</shortcut> Inspection Type | 20 00 00 00       | 진행할 검사 타입 <br/> ['X2 Tray Transfer Calibration' = 0x20 = 32]           | [참고](#request-inspectiontype) | [참고](Inspection-Type.md) |
| <shortcut>6</shortcut> Trigger Type    | 00 00 00 00       | 검사 카메라의 트리거 타입 <br/> ['Fail' = 0x00 = 0 (**캘리브레이션 Request에서는 의미 없음**)] | [참고](#request-triggertype)    | [참고](Trigger-Type.md)    |
| <shortcut>7</shortcut> Capture Done    | 00 00 00 00       | 검사 결과에 대한 에러타입 <br/> [Calibration 시 0 고정]                              | [참고](#request-capturedone)              | [참고](Capture-Done.md)                  |
| <shortcut>8</shortcut> X1orX2          | 00 00 00 00       | 카메라와 붙어있는 MultiPicker 정보 <br/> ['X2' = 0x01 = 1]                       | [참고](#request-x1orx2)         | [참고](X1orX2.md)          |

### Response Table {id="response-table"}
| 필드명                                      | 필드 값 (모두 4byte단위) | 필드 값 추가 설명                                                            | 검사에 해당되는 필드 설명                            | 필드 정보                      |
|------------------------------------------|-------------------|-----------------------------------------------------------------------|-------------------------------------------|----------------------------|
| <shortcut>1</shortcut> Prefix            | FF FF FF FF       | 모든 검사 packet의 Prefix값 <br/> [0xffffffff 로 고정]                         | [참고](#response-prefix)           | [참고](Prefix.md)            |
| <shortcut>2</shortcut> Data Length       | 2c 00 00 00       | Response Packet 에 담아 보내야할 필드의 갯수는 총 11개로, 각 필드를 4바이트로 총 44 바이트를 전송한다. | [참고](#response-datalength)       | [참고](Data-Length.md)       |
| <shortcut>3</shortcut> Common Header     | 01 00 00 00       | 패킷의 역할 <br/> ['검사 결과' = 0x01 = 1]                                     | [참고](#response-commonheader)     | [참고](Common-Header.md)     |
| <shortcut>4</shortcut> Camera ID         | 04 00 00 00       | 카메라 ID 값 <br/> ['X2 Setting Camera' = 0x05 = 5]                       | [참고](#response-cameraid)         | [참고](Camera-ID.md)         |
| <shortcut>5</shortcut> Inspection Type   | 16 00 00 00       | 검사의 타입. <br/> ['X2 Tray Transfer Calibration' = 0x20 = 32]            | [참고](#response-inspectiontype)   | [참고](Inspection-Type.md)   |
| <shortcut>6</shortcut> Inspection Result | 01 00 00 00       | 검사 결과 <br/> ['Success' = 0x01 = 1]                                    | [참고](#response-inspectionresult) | [참고](Inspection-Result.md) |
| <shortcut>7</shortcut> Error Type        | 00 00 00 00       | 검사 결과에 대한 에러 타입 <br/>  [Calibration 0 고정]                             | [참고](#response-errortype)        | [참고](Error-Type.md)        |
| <shortcut>8</shortcut> X Offset          | 00 00 00 00       | 검사 X Offset 결과 <br/> [0x00 = 0(mm)]                                   | [참고](#response-xoffset)          | [참고](X-Offset.md)          |
| <shortcut>9</shortcut> Y Offset          | 00 00 00 00       | 검사 Y Offset 결과 <br/> [0x00 = 0(mm)]                                   | [참고](#response-yoffset)          | [참고](Y-Offset.md)          |
| <shortcut>10</shortcut> T Offset         | 00 00 00 00       | 검사 T Offset 결과 <br/> [0x00 = 0(radius)]                               | [참고](#response-toffset)          | [참고](T-Offset.md)          |
| <shortcut>11</shortcut> X1orX2           | 00 00 00 00       | 카메라와 붙어있는 MultiPicker 정보 <br/> ['X2' = 0x01 = 1]                      | [참고](#response-x1orx2)           | [참고](X1orX2.md)            |


### Request

#### Prefix
Packet Body의 시작점 Prefix [0xffffffff]

#### Data Length (UInt32) {id="request-datalength"}
Packet Body의 크기 [0x20 = 32]

#### Common Header (UInt32) {id="request-commonheader"}
패킷 송신 PC 에서 해당 패킷을 보내는 목적 [0x010001 = 검사 요청]

#### Camera ID (UInt32) {id="request-cameraid"}
이미지를 획득할 카메라 번호 [0x05 = X2 Setting]

#### Inspection Type (UInt32) {id="request-inspectiontype"}
실시해야 하는 검사의 번호 [0x20 = 32]

#### Trigger Type (UInt32) {id="request-triggertype"}
todo

#### Capture Done (UInt32) {id="request-capturedone"}
todo

#### X1orX2 (UInt32) {id="request-x1orx2"}
Camera Id에 해당하는 카메라(X1 Setting, X2 Setting)와 붙어있는 Multipicker의 번호 [0x01 = Multipicker 2]
- 0x00 : Multipicker 1
- 0x01 : Multipicker 2

### Response

#### Prefix (UInt32) {id="response-prefix"}
Packet Body의 시작점 Prefix [0xffffffff]

#### Data Length (UInt32) {id="response-datalength"}
Packet Body의 크기 [0x2c = 44]

#### Common Header (UInt32) {id="response-commonheader"}
패킷 송신 PC 에서 해당 패킷을 보내는 목적 [0x01 = 검사에 대한 결과]

#### Camera ID (UInt32) {id="response-cameraid"}
이미지를 획득할 카메라 번호 [0x05 = X2 Setting] [ByPass]

#### Inspection Type (UInt32) {id="response-inspectiontype"}
실시해야 하는 검사의 번호 [0x20 = 32] [ByPass]

#### Inspection Result (UInt32) {id="response-inspectionresult"}
비전에서 Offset 계산이 정상적으로 이루어졌는지 여부
- 0x00 : Fail => Picker의 중심과 이미지 중심의 Offset 계산이 정상적으로 이루어지지 않음
- 0x01 : Success => Pciker의 중심과 이미지 중심의 Offset 계산이 정상적으로 이루어짐

#### Error Type (UInt32) {id="response-errortype"}
`Inspection Result`가 0(Fail)일 경우, 발생한 에러에 대한 번호
- **Calibration시에는 Request, Response 패킷의 `Error Type`은 0으로 고정**

#### X Offset (Int32) {id="response-xoffset"}
`Camera Id`에 해당하는 카메라로 촬영한 이미지의 중심 X 값과 검사 대상의 중심 X 값의 차이에 대한 소숫점 세자리까지 계산한 mm 오프셋 값 [검사 결과]
- Offset 값이 음수인 경우 2의 보수를 취함
- **X1 Tray Transfer 3-Point Calibration** => 이미지의 중심 X 값과 Tray의 홀의 중심 X 값의 차이값을 소숫점 세자리까지 계산한 mm 오프셋 값 * 1000
- 자재가 달라질 경우 Vision Table의 모양이 달라짐 - 홀 중심값 구할 때의 Inspection 로직이 변경되어야 할 수 있음

#### Y Offset (Int32) {id="response-yoffset"}
`Camera Id`에 해당하는 카메라로 촬영한 이미지의 중심 Y 값과 검사 대상의 중심 Y 값의 차이에 대한 소숫점 세자리까지 계산한 mm 오프셋 값 [검사 결과]
- Offset 값이 음수인 경우 2의 보수를 취함
- **X1 Tray Transfer 3-Point Calibration** => 이미지의 중심 Y 값과 Tray의 홀의 중심 Y 값의 차이값을 소숫점 세자리까지 계산한 mm 오프셋 값 * 1000
- 자재가 달라질 경우 Tray의 모양이 달라짐 - 홀 중심값 구할 때의 Inspection 로직이 변경되어야 할 수 있음

#### T Offset (Int32) {id="response-toffset"}
`Camera Id`에 해당하는 카메라로 촬영한 이미지의 피커의 기울어진 Degree값 * 1000 으로 계산한 오프셋 값 [검사 결과] (**Picker Pad Calibration 에서만 해당 T Offset 값을 구함**)
- Offset 값이 음수인 경우 2의 보수를 취함
- **X2 Tray Transfer 3-Point Calibration 에서는 값을 구하지 않으므로 [0x00] 고정**

#### X1orX2 (UInt32) {id="response-x1orx2"}
`Camera Id`에 해당하는 카메라(X1 Setting, X2 Setting)와 붙어있는 Multipicker의 번호 [0x01 = Multipicker 2] [ByPass]
- 0x00 : Multipicker X1
- 0x01 : Multipicker X2

Request
: hi

<seealso>
    <!--Provide links to related how-to guides, overviews, and tutorials.-->
</seealso>
