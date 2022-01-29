## 현재 위치 기반으로 수영장 위치 정보 가져오기

현재 위치(선택한 위치)를와 지도 확대 단계를 기반으로 주변 수영장 정보를 가져오는 기능입니다. 

GET으로 parameter와 함께 요청하고 응답은 JSON 객체로 받습니다. 

parameter가 누락되거나 잘못된 parameter를 입력하는 경우 400 에러 응답을 받습니다. 


```
GET backswim/api/pool/getpoolmapforlocate
HOST : ip 
```
### Parameter

|Name|Type|Description|Required|
|---|---|---|---|
|latitude|Double|위도 정보| O|
|longitude|Double|경도 정보 | O|
|MapLevel|Integer|지도 확대 레벨 정보|O|

### Response

* 기본 API Info

|Name|Type|Description|Required|
|---|---|---|---|
|statusCode|Integer|Http Status 응답 코드|o|
|message|String|Http Status 메시지|O|
|data|Object|요청 api에 맞는 데이터|X| <- 결과에 따라 null 일수 있음

* Success DataInfo

|Name|Type|Description|Required|
|---|---|---|---|
|totalCount|Integer|api 검색 결과시 전체 결과 수|O|
|pool|Object array |api 검색 결과시 도출되는 데이터 | O|

* Success Pool Info

|Name|Type|Description|Required|
|---|---|---|---|
|id|Integer| id값 |O|
|placeName|String|수영장 이름|O|
|roadAddressName|String|도로명 주소|x|
|longitude|Double|경도|O|
|latitude|Double|위도|O|
|addressName|String| 주소 | X|
|phone|String|전화번호|X|


### Sample



* Request
```

GET "http://host/backswim/api/pool/getpoolmapforlocate /

--data : longitude= 127.0770100 / latitude = 37.49174939 / mapLevel = 5

```

* Response
```
HTTP/1.1/ 200 OK
Content-Type: application/json;charset=UTF-8


{
    "statusCode": 200,
    "message": "SUCCESS",
    "data": {
        "totalCount": 5,
        "pool": [
            {
                "id": 11586061,
                "placeName": "수서청소년수련관 수영장",
                "roadAddressName": "서울 강남구 광평로 144",
                "longitude": 127.089059042826,
                "latitude": 37.4836787128788,
                "addressName": "서울 강남구 수서동 749",
                "phone": "02-2226-3611",
                "seq": 1
            },
            {
                "id": 19599160,
                "placeName": "강남주민편익시설 수영장",
                "roadAddressName": "서울 강남구 남부순환로 3318",
                "longitude": 127.09252194348895,
                "latitude": 37.493536678619755,
                "addressName": "서울 강남구 수서동 753",
                "phone": "02-3412-2171",
                "seq": 2
            },
            {
                "id": 27101697,
                "placeName": "우성수영장",
                "roadAddressName": "서울 강남구 개포로110길 15",
                "longitude": 127.077010077185,
                "latitude": 37.4917493984336,
                "addressName": "서울 강남구 일원동 615",
                "phone": "02-3411-7773",
                "seq": 3
            },
            {
                "id": 27311701,
                "placeName": "양재천물놀이장",
                "roadAddressName": "",
                "longitude": 127.06113184576,
                "latitude": 37.4890520551535,
                "addressName": "서울 강남구 개포동 648-1",
                "phone": "",
                "seq": 4
            },
            {
                "id": 1253672625,
                "placeName": "스윔존",
                "roadAddressName": "서울 강남구 역삼로 546",
                "longitude": 127.062872372283,
                "latitude": 37.5042853595185,
                "addressName": "서울 강남구 대치동 967",
                "phone": "02-567-9887",
                "seq": 5
            }
        ]
    }
}
```

getpoolmapforlocate API Fail cause parameter wrong type 
HTTP/1.1/ 400 BAD REQUEST
Content-Type: application/json;charset=UTF-8

```
{
    "statusCode": 400,
    "message": "WRONG TYPE",
    "data": null
}
```

* 실패 양식은 모두 위의 양식과 동일합니다.


## 2. 수영장 상세 정보 API 
선택한 수영장에 대한 이용 요금 레인수 운영 시간에 대한 상세 정보 도출 API

```
GET backswim/api/pooldetail/getpooldetail
HOST : ip 
```

### Parameter

|Name|Type|Description|Required|
|---|---|---|---|
|id|Integer|수영장 ID| O|

### Response

* 기본 API Info

|Name|Type|Description|Required|
|---|---|---|---|
|statusCode|Integer|Http Status 응답 코드|o|
|message|String|Http Status 메시지|O|
|data|Object|요청 api에 맞는 데이터|X| <- 결과에 따라 null 일수 있음

* Success DataInfo

|Name|Type|Description|Required|
|---|---|---|---|
|totalCount|Integer|api 검색 결과시 전체 결과 수|O|
|pooldetail|Object|api 검색 결과시 도출되는 수영장 상세 정보 데이터 | O|

* Success pooldetail Info

|Name|Type|Description|Required|
|---|---|---|---|
|id|Integer| id값 |O|
|monOpen|Time| 월요일 개장시간| O|
|monClose|Time| 월요일 폐장시간| O|
|tueOpen|Time| 화요일 개장시간| O|
|tueClose|Time| 화요일 폐장시간| O|
|wedOpen|Time| 수요일 개장시간| O|
|wedClose|Time| 수요일 폐장시간| O|
|thurOpen|Time| 목요일 개장시간| O|
|thurClose|Time| 목요일 폐장시간| O|
|friOpen|Time| 금요일 개장시간| O|
|friClose|Time| 금요일 폐장시간| O|
|satOpen|Time| 토요일 개장시간| O|
|satClose|Time| 토요일 폐장시간| O|
|sunOpen|Time| 일요일 개장시간| O|
|sunClose|Time| 일요일 폐장시간| O|
|status|Integer| 현재 운영 현황| O|
|url|String| 홈페이지| O|
### Sample

##### status 1 은 운영중 9 는 운영 중지 8은 운영 예정 입니다. 

* Request
```

GET "http://host/backswim/api/pooldetail/getpooldetail /

--data : id : 7865067

```

* Response 

```
HTTP/1.1/ 200 OK
Content-Type: application/json;charset=UTF-8

{
    "statusCode": 200,
    "message": "OK",
    "data": {
        "totalCount": 1,
        "poolDetail": {
            "id": 7865067,
            "monOpen": "08:00:00",
            "monClose": "21:00:00",
            "tueOpen": "08:00:00",
            "tueClose": "21:00:00",
            "wedOpen": "08:00:00",
            "wedClose": "21:00:00",
            "thurOpen": "08:00:00",
            "thurClose": "21:00:00",
            "friOpen": "08:00:00",
            "friClose": "21:00:00",
            "satOpen": "08:00:00",
            "satClose": "21:00:00",
            "sunOpen": "08:00:00",
            "sunClose": "21:00:00",
            "price": 0,
            "status": 1,
            "url" : "https://mpllc.sen.go.kr/mpllc/html.do?menu_idx=143"
        }
    }
}

```

getpooldetail API Fail cause parameter wrong type 
HTTP/1.1/ 400 BAD REQUEST
Content-Type: application/json;charset=UTF-8

```
{
    "statusCode": 400,
    "message": "WRONG TYPE",
    "data": null
}
```

* 실패 양식은 모두 위의 양식과 동일합니다.


## 지역 검색 수영장 정보 가져오기 API

지역을 4단계로 나누어 해당 지역에 맞는 수영장 정보를 수신. 

GET으로 parameter와 함께 요청하고 응답은 JSON 객체로 수신. 

parameter의 null값이 있을경우 400 statusCode and Parameter Error Response

```
GET backswim/api/poolsearch/searchaddress
HOST : ip 
```
### Parameter

|Name|Type|Description|Required|
|---|---|---|---|
|firstAddress|String| 광역시 , 도 파라미터| O|
|secondAddress|String|광역시일경우 구 , 군  , 지 정보 파라미터 | O|
|thirdAddress|String |동 정도 , 일부 지역에서 구 Ex)수원시 팔당구|O|
|fourthAddress|String|thirdAddress가 존재할경우 동 , 리 정보 파라미터 |O|
 
Ex) 서울 지역에 대한 수영장 정보를 얻고 싶으면 firstAddress에 서울만 넣고 나머지는 공백처리 ""를 request해주시면 됩니다. 

### Response

* 기본 API Info

|Name|Type|Description|Required|
|---|---|---|---|
|statusCode|Integer|Http Status 응답 코드|o|
|message|String|Http Status 메시지|O|
|data|Object|요청 api에 맞는 데이터|X| <- 결과에 따라 null 일수 있음

* Success DataInfo

|Name|Type|Description|Required|
|---|---|---|---|
|totalCount|Integer|api 검색 결과시 전체 결과 수|O|
|pool|Object array |api 검색 결과시 도출되는 데이터 | O|

* Success Pool Info

|Name|Type|Description|Required|
|---|---|---|---|
|id|Integer| id값 |O|
|placeName|String|수영장 이름|O|
|roadAddressName|String|도로명 주소|x|
|longitude|Double|경도|O|
|latitude|Double|위도|O|
|addressName|String| 주소 | X|
|phone|String|전화번호|X|


### Sample



* Request
```

GET "http://host/backswim/api/poolsearch/searchaddress /

--data : firstAddress= "서울" / secondAddress="강남구" / thirdAddress="" / fourthAddress=""

```

* Response

Success searchAddress 

```
HTTP/1.1/ 200 OK
Content-Type: application/json;charset=UTF-8

{
    "statusCode": 200,
    "message": "OK",
    "data": {
        "totalCount": 7,
        "pool": [
            {
                "id": 8003272,
                "placeName": "역삼청소년수련관 수영장",
                "roadAddressName": "서울 강남구 논현로64길 7",
                "longitude": 127.040917128074,
                "latitude": 37.4940992186289,
                "addressName": "서울 강남구 역삼동 776-8",
                "phone": "02-550-3600",
                "seq": 1
            },
            {
                "id": 11586061,
                "placeName": "수서청소년수련관 수영장",
                "roadAddressName": "서울 강남구 광평로 144",
                "longitude": 127.089059042826,
                "latitude": 37.4836787128788,
                "addressName": "서울 강남구 수서동 749",
                "phone": "02-2226-3611",
                "seq": 2
            },
            {
                "id": 19599160,
                "placeName": "강남주민편익시설 수영장",
                "roadAddressName": "서울 강남구 남부순환로 3318",
                "longitude": 127.09252194348895,
                "latitude": 37.493536678619755,
                "addressName": "서울 강남구 수서동 753",
                "phone": "02-3412-2171",
                "seq": 3
            },
            {
                "id": 27101697,
                "placeName": "우성수영장",
                "roadAddressName": "서울 강남구 개포로110길 15",
                "longitude": 127.077010077185,
                "latitude": 37.4917493984336,
                "addressName": "서울 강남구 일원동 615",
                "phone": "02-3411-7773",
                "seq": 4
            },
            {
                "id": 240120722,
                "placeName": "도곡스포츠센터 CH수영교실",
                "roadAddressName": "서울 강남구 선릉로64길 33",
                "longitude": 127.054463602754,
                "latitude": 37.4995087993125,
                "addressName": "서울 강남구 대치동 924-10",
                "phone": "010-2769-0109",
                "seq": 5
            },
            {
                "id": 305253612,
                "placeName": "정두희수영교실 도곡점",
                "roadAddressName": "서울 강남구 선릉로64길 33",
                "longitude": 127.054480541204,
                "latitude": 37.4994745532704,
                "addressName": "서울 강남구 대치동 924-10",
                "phone": "",
                "seq": 6
            },
            {
                "id": 1253672625,
                "placeName": "스윔존",
                "roadAddressName": "서울 강남구 역삼로 546",
                "longitude": 127.062872372283,
                "latitude": 37.5042853595185,
                "addressName": "서울 강남구 대치동 967",
                "phone": "02-567-9887",
                "seq": 7
            }
        ]
    }
}
```

fail searchaddress
```
{
    "statusCode": 400,
    "message": "PARAMETER ERROR",
    "data": null
}
```
4. 