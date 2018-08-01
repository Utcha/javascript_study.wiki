{
	"id": "b960f3f2-faf3-53b3-81ec-2b266c1d484e",
	"name": "KT",
	"description": "",
	"order": [
		"599f76ba-9497-fadf-95ba-20c8e63fc44a",
		"d23dcf80-437c-aa52-5192-a3b26f81e81a",
		"04cce4b3-4512-b9f3-4cb9-46c68cecea0e",
		"89bd4ada-8312-1d04-789e-389d44a32c45",
		"520e069b-2f56-b1b0-8f6f-302066044598",
		"3510a80c-6c44-1bf0-be9b-202dd745f637"
	],
	"folders": [],
	"folders_order": [],
	"timestamp": 1531189435758,
	"owner": "390793",
	"public": false,
	"requests": [
		{
			"id": "04cce4b3-4512-b9f3-4cb9-46c68cecea0e",
			"headers": "Accept: application/json\n",
			"headerData": [
				{
					"key": "Accept",
					"value": "application/json",
					"description": "",
					"enabled": true
				}
			],
			"url": "https://gis.kt.com/lbs/rp?sx=944988&sy=1956420&ex=950204&ey=1943588&key=df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750",
			"queryParams": [
				{
					"key": "sx",
					"value": "944988",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "sy",
					"value": "1956420",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "ex",
					"value": "950204",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "ey",
					"value": "1943588",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "key",
					"value": "df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750",
					"equals": true,
					"description": "",
					"enabled": true
				}
			],
			"preRequestScript": null,
			"pathVariables": {},
			"pathVariableData": [],
			"method": "GET",
			"data": null,
			"dataMode": "params",
			"tests": null,
			"currentHelper": "normal",
			"helperAttributes": {},
			"time": 1531991078260,
			"name": "Route search - reference",
			"description": "",
			"collectionId": "b960f3f2-faf3-53b3-81ec-2b266c1d484e",
			"responses": []
		},
		{
			"id": "3510a80c-6c44-1bf0-be9b-202dd745f637",
			"headers": "Authorization: bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750\nContent-Type: Application/json\nAccept: Application/json\nAccept-Language: ko-KR\n",
			"headerData": [
				{
					"key": "Authorization",
					"value": "bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750",
					"description": "",
					"enabled": true
				},
				{
					"key": "Content-Type",
					"value": "Application/json",
					"description": "",
					"enabled": true
				},
				{
					"key": "Accept",
					"value": "Application/json",
					"description": "",
					"enabled": true
				},
				{
					"key": "Accept-Language",
					"value": "ko-KR",
					"description": "",
					"enabled": true
				}
			],
			"url": "https://gis.kt.com/search/v1.0/utilities/autocomplete?terms=양",
			"queryParams": [
				{
					"key": "terms",
					"value": "양",
					"equals": true,
					"description": "",
					"enabled": true
				}
			],
			"pathVariables": {},
			"pathVariableData": [],
			"preRequestScript": null,
			"method": "GET",
			"collectionId": "b960f3f2-faf3-53b3-81ec-2b266c1d484e",
			"data": null,
			"dataMode": "params",
			"name": "Search - poi",
			"description": "",
			"descriptionFormat": "html",
			"time": 1533085914282,
			"version": 2,
			"responses": [],
			"tests": null,
			"currentHelper": "normal",
			"helperAttributes": {}
		},
		{
			"id": "520e069b-2f56-b1b0-8f6f-302066044598",
			"headers": "Authorization: bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750\nContent-Type: Application/json\nAccept: Application/json\nAccept-Language: ko-KR\n",
			"headerData": [
				{
					"key": "Authorization",
					"value": "bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750",
					"description": "",
					"enabled": true
				},
				{
					"key": "Content-Type",
					"value": "Application/json",
					"description": "",
					"enabled": true
				},
				{
					"key": "Accept",
					"value": "Application/json",
					"description": "",
					"enabled": true
				},
				{
					"key": "Accept-Language",
					"value": "ko-KR",
					"description": "",
					"enabled": true
				}
			],
			"url": "https://gis.kt.com/search/v1.0/utilities/autocomplete?terms=양",
			"queryParams": [
				{
					"key": "terms",
					"value": "양",
					"equals": true,
					"description": "",
					"enabled": true
				}
			],
			"pathVariables": {},
			"pathVariableData": [],
			"preRequestScript": null,
			"method": "GET",
			"collectionId": "b960f3f2-faf3-53b3-81ec-2b266c1d484e",
			"data": null,
			"dataMode": "params",
			"name": "Search - Atuto complete",
			"description": "",
			"descriptionFormat": "html",
			"time": 1533085914282,
			"version": 2,
			"responses": [],
			"tests": null,
			"currentHelper": "normal",
			"helperAttributes": {}
		},
		{
			"id": "599f76ba-9497-fadf-95ba-20c8e63fc44a",
			"headers": "Authorization: KakaoAK bd0db48cedae54ba945af6817a218eba\n",
			"headerData": [
				{
					"key": "Authorization",
					"value": "KakaoAK bd0db48cedae54ba945af6817a218eba",
					"description": "",
					"enabled": true
				}
			],
			"url": "https://dapi.kakao.com/v2/local/search/address.json?query=서울 서초구 우면동 17",
			"queryParams": [
				{
					"key": "query",
					"value": "서울 서초구 우면동 17",
					"equals": true,
					"description": "",
					"enabled": true
				}
			],
			"pathVariables": {},
			"pathVariableData": [],
			"preRequestScript": null,
			"method": "GET",
			"collectionId": "b960f3f2-faf3-53b3-81ec-2b266c1d484e",
			"data": null,
			"dataMode": "params",
			"name": "다음 rest api 주소로 정보 얻어오기",
			"description": "",
			"descriptionFormat": "html",
			"time": 1531190191098,
			"version": 2,
			"responses": [],
			"tests": null,
			"currentHelper": "normal",
			"helperAttributes": {}
		},
		{
			"id": "89bd4ada-8312-1d04-789e-389d44a32c45",
			"headers": "",
			"headerData": [],
			"url": "https://gis.kt.com/sdk/route/v1.3?start=944988,1956420&end=950204,1943588&key=df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750",
			"queryParams": [
				{
					"key": "start",
					"value": "944988,1956420",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "end",
					"value": "950204,1943588",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "key",
					"value": "df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750",
					"equals": true,
					"description": "",
					"enabled": true
				}
			],
			"preRequestScript": null,
			"pathVariables": {},
			"pathVariableData": [],
			"method": "GET",
			"data": null,
			"dataMode": "params",
			"version": 2,
			"tests": null,
			"currentHelper": "normal",
			"helperAttributes": {},
			"time": 1532666088206,
			"name": "Route search - wiki",
			"description": "",
			"collectionId": "b960f3f2-faf3-53b3-81ec-2b266c1d484e",
			"responses": []
		},
		{
			"id": "d23dcf80-437c-aa52-5192-a3b26f81e81a",
			"headers": "//application/json: \n",
			"headerData": [
				{
					"key": "application/json",
					"value": "",
					"description": "",
					"enabled": false
				}
			],
			"url": "https://gis.kt.com/routes/driving?origin=944988%2C1956420&destination=950204%2C1943588&crs=UTMK&reqcode=VIEWER&verify=false&linkmatch=false&speed=default&time=default&cost=default&h=zero&cutters=ferry%2Cleveling&datetime=&realtimeUpdate=&highpass=false&bearing=-1&horizontal_accuracy=-1&key=df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750",
			"queryParams": [
				{
					"key": "origin",
					"value": "944988%2C1956420",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "destination",
					"value": "950204%2C1943588",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "crs",
					"value": "UTMK",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "reqcode",
					"value": "VIEWER",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "verify",
					"value": "false",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "linkmatch",
					"value": "false",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "speed",
					"value": "default",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "time",
					"value": "default",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "cost",
					"value": "default",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "h",
					"value": "zero",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "cutters",
					"value": "ferry%2Cleveling",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "datetime",
					"value": "",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "realtimeUpdate",
					"value": "",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "carType",
					"value": "%EF%BF%BD%EF%BF%BD%EF%BF%BD%EF%BF%BD1",
					"equals": true,
					"description": "",
					"enabled": false
				},
				{
					"key": "highpass",
					"value": "false",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "bearing",
					"value": "-1",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "horizontal_accuracy",
					"value": "-1",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "key",
					"value": "df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750",
					"equals": true,
					"description": "",
					"enabled": true
				}
			],
			"pathVariables": {},
			"pathVariableData": [],
			"preRequestScript": null,
			"method": "GET",
			"collectionId": "b960f3f2-faf3-53b3-81ec-2b266c1d484e",
			"data": null,
			"dataMode": "params",
			"name": "Route search",
			"description": "",
			"descriptionFormat": "html",
			"time": 1531966765502,
			"version": 2,
			"responses": [],
			"tests": null,
			"currentHelper": "normal",
			"helperAttributes": {}
		}
	]
}