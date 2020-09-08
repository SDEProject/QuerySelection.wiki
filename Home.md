# Utility API

**GET** /query_selection/query_selection/

GET parameters:
```json
{
  "comune": "",
  "class_to": "",
  "checkin": "",
  "subject": "",
  "region": "",
  "poi_activity_from": "",
  "poi_activity_to": "",
  "path_number": "",
  "information": "",
  "shop_enum": "",
  "order": "",
  "path_difficulty": "",
  "info_equipment": "",
  "durata": ""
}
```

Response: 200
```json
{ 
  "query": "" 
}
```

Response: 400
```json
{ 
  "text": "Query selection failed" 
}
```


