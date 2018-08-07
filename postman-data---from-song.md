{
	"id": "a5917482-e53c-bbab-0aa4-eff97674a131",
	"name": "KT eomaster Search API (for demo site)",
	"description": "",
	"order": [
		"d2a6f24c-b730-1c33-c1cf-959472d6540d",
		"791989d9-9be7-b33e-f287-4ca8b89d5561",
		"b526a31a-9362-4230-0bd6-04795da6cb92",
		"2e94a0ce-fa32-f78f-4b58-308cd3f91c6a",
		"0b55b2dd-29b9-6e4c-0432-fead50ec8f06",
		"940b5827-d8a0-94fb-a4c2-c33a1167d1ad"
	],
	"folders": [],
	"folders_order": [],
	"timestamp": 1531727048827,
	"owner": "1555649",
	"public": false,
	"requests": [
		{
			"id": "0b55b2dd-29b9-6e4c-0432-fead50ec8f06",
			"headers": "Content-Type: application/json\nAuthorization: Bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750\n",
			"headerData": [
				{
					"key": "Content-Type",
					"value": "application/json",
					"description": "",
					"enabled": true
				},
				{
					"key": "Authorization",
					"value": "Bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750",
					"description": "",
					"enabled": true
				}
			],
			"url": "https://gis.kt.com/search/v1.0/utilities/autocomplete?text=이마",
			"queryParams": [
				{
					"key": "text",
					"value": "이마",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "sortBy",
					"value": "distance",
					"enabled": false
				}
			],
			"preRequestScript": "",
			"pathVariables": {},
			"pathVariableData": [],
			"method": "GET",
			"data": [],
			"dataMode": "params",
			"version": 2,
			"tests": "tests[\"Status code is 200\"] = responseCode.code === 200;\ntests[\"Response time is less than 1000ms\"] = responseTime < 1000;",
			"currentHelper": "normal",
			"helperAttributes": {},
			"time": 1531727414537,
			"name": "Autocomplete",
			"description": "",
			"collectionId": "a5917482-e53c-bbab-0aa4-eff97674a131",
			"responses": []
		},
		{
			"id": "2e94a0ce-fa32-f78f-4b58-308cd3f91c6a",
			"headers": "Content-Type: application/json\nAuthorization: Bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750\n",
			"headerData": [
				{
					"key": "Content-Type",
					"value": "application/json",
					"description": "",
					"enabled": true
				},
				{
					"key": "Authorization",
					"value": "Bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750",
					"description": "",
					"enabled": true
				}
			],
			"url": "https://gis.kt.com/search/v1.0/utilities/geocode?point.lat=37.57248346602092&point.lng=126.97783179988551",
			"queryParams": [
				{
					"key": "point.lat",
					"value": "37.57248346602092",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "sortBy",
					"value": "distance",
					"enabled": false
				},
				{
					"key": "point.lng",
					"value": "126.97783179988551",
					"equals": true
				}
			],
			"preRequestScript": "",
			"pathVariables": {},
			"pathVariableData": [],
			"method": "GET",
			"data": [],
			"dataMode": "params",
			"version": 2,
			"tests": "tests[\"Status code is 200\"] = responseCode.code === 200;\ntests[\"Response time is less than 1000ms\"] = responseTime < 1000;",
			"currentHelper": "normal",
			"helperAttributes": {},
			"time": 1531727649828,
			"name": "ReverseGeocode",
			"description": "",
			"collectionId": "a5917482-e53c-bbab-0aa4-eff97674a131",
			"responses": []
		},
		{
			"id": "791989d9-9be7-b33e-f287-4ca8b89d5561",
			"headers": "Content-Type: application/json\nAuthorization: Bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750\n",
			"headerData": [
				{
					"key": "Content-Type",
					"value": "application/json",
					"description": "",
					"enabled": true
				},
				{
					"key": "Authorization",
					"value": "Bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750",
					"description": "",
					"enabled": true
				}
			],
			"url": "https://gis.kt.com/search/v1.0/pois",
			"queryParams": [
				{
					"key": "sortBy",
					"value": "distance",
					"enabled": false
				}
			],
			"preRequestScript": "",
			"pathVariables": {},
			"pathVariableData": [],
			"method": "POST",
			"data": [],
			"dataMode": "raw",
			"version": 2,
			"tests": "tests[\"Status code is 200\"] = responseCode.code === 200;\ntests[\"Response time is less than 1000ms\"] = responseTime < 1000;",
			"currentHelper": "normal",
			"helperAttributes": {},
			"time": 1531727536275,
			"name": "POI_검색",
			"description": "",
			"collectionId": "a5917482-e53c-bbab-0aa4-eff97674a131",
			"responses": [],
			"rawModeData": "{\n\t\"terms\": \"kt 광화문\",\n\t\"point\": {\n\t\t\"lat\":\"37.57248346602092\",\n\t\t\"lng\":\"126.97783179988551\"\n\t},\n\t\"sortBy\": \"relevance\",\n\t\"numberOfResults\":10,\n\t\"start\":0\n}"
		},
		{
			"id": "940b5827-d8a0-94fb-a4c2-c33a1167d1ad",
			"headers": "Content-Type: application/json\nAuthorization: Bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750\n",
			"headerData": [
				{
					"key": "Content-Type",
					"value": "application/json",
					"description": "",
					"enabled": true
				},
				{
					"key": "Authorization",
					"value": "Bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750",
					"description": "",
					"enabled": true
				}
			],
			"url": "https://gis.kt.com/search/v1.0/utilities/stepbystep?siDo=서울특별시&siGunGu=서초구",
			"queryParams": [
				{
					"key": "siDo",
					"value": "서울특별시",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "initialConsonant",
					"value": "ㅅ",
					"equals": true,
					"description": "",
					"enabled": false
				},
				{
					"key": "siGunGu",
					"value": "서초구",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "eupMyeonDong",
					"value": "우면동",
					"equals": true,
					"description": "",
					"enabled": false
				}
			],
			"preRequestScript": "",
			"pathVariables": {},
			"pathVariableData": [],
			"method": "GET",
			"data": [],
			"dataMode": "params",
			"version": 2,
			"tests": "tests[\"Status code is 200\"] = responseCode.code === 200;\ntests[\"Response time is less than 1000ms\"] = responseTime < 1000;",
			"currentHelper": "normal",
			"helperAttributes": {},
			"time": 1531787254047,
			"name": "StepByStep",
			"description": "",
			"collectionId": "a5917482-e53c-bbab-0aa4-eff97674a131",
			"responses": []
		},
		{
			"id": "b526a31a-9362-4230-0bd6-04795da6cb92",
			"headers": "Content-Type: application/json\nAuthorization: Bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750\n",
			"headerData": [
				{
					"key": "Content-Type",
					"value": "application/json",
					"description": "",
					"enabled": true
				},
				{
					"key": "Authorization",
					"value": "Bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750",
					"description": "",
					"enabled": true
				}
			],
			"url": "https://gis.kt.com/search/v1.0/utilities/geocode?addressText=태봉로 151",
			"queryParams": [
				{
					"key": "addressText",
					"value": "태봉로 151",
					"equals": true,
					"description": "",
					"enabled": true
				},
				{
					"key": "sortBy",
					"value": "distance",
					"enabled": false
				}
			],
			"preRequestScript": "",
			"pathVariables": {},
			"pathVariableData": [],
			"method": "GET",
			"data": [],
			"dataMode": "params",
			"version": 2,
			"tests": "tests[\"Status code is 200\"] = responseCode.code === 200;\ntests[\"Response time is less than 1000ms\"] = responseTime < 1000;",
			"currentHelper": "normal",
			"helperAttributes": {},
			"time": 1531727410046,
			"name": "Geocode",
			"description": "",
			"collectionId": "a5917482-e53c-bbab-0aa4-eff97674a131",
			"responses": []
		},
		{
			"id": "d2a6f24c-b730-1c33-c1cf-959472d6540d",
			"headers": "Content-Type: application/json\nAuthorization: Bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750\n",
			"headerData": [
				{
					"key": "Content-Type",
					"value": "application/json",
					"description": "",
					"enabled": true
				},
				{
					"key": "Authorization",
					"value": "Bearer df21e533e679ef05f19ab3e318085f629da782757fdc5c65d31bb6815687f18a61711750",
					"description": "",
					"enabled": true
				}
			],
			"url": "https://gis.kt.com/search/v1.0/pois/c0396a4a-5d79-3aae-9c2f-2f18d7b9ee5e",
			"queryParams": [
				{
					"key": "sortBy",
					"value": "distance",
					"enabled": false
				}
			],
			"preRequestScript": "",
			"pathVariables": {},
			"pathVariableData": [],
			"method": "GET",
			"data": [],
			"dataMode": "params",
			"version": 2,
			"tests": "tests[\"Status code is 200\"] = responseCode.code === 200;\ntests[\"pois[0].name\"] = responseBody.has(\"kt연구개발센터\");\ntests[\"Response time is less than 1000ms\"] = responseTime < 1000;",
			"currentHelper": "normal",
			"helperAttributes": {},
			"time": 1531727401088,
			"name": "POI_ID",
			"description": "",
			"collectionId": "a5917482-e53c-bbab-0aa4-eff97674a131",
			"responses": []
		}
	]
}