## EVA AI方向接口说明

1. 查询指定用户的日程
```
curl --location 'https://dev.slfuture.cn/eva/api/mcp/calendar/events?user_id=1&start_date=2025-12-30T00%3A00%3A00&end_date=2025-12-30T23%3A00%3A00&assignee_filter=created_by_me' \
--header 'Eva-Token: 232'
```
```
{
    "code": 0,
    "msg": null,
    "data": [
        {
            "id": "null",
            "title": "程碑评审3",
            "tag": "Strategy",
            "priority": "Medium",
            "start_time": "2025-12-30T09:00+08:00",
            "end_time": "2025-12-30T11:00+08:00",
            "repeat": "FREQ=DAILY;INTERVAL=1;BYHOUR=9;BYMINUTE=0",
            "description": "Q1项目里程碑评审会议，需要准备演示材料2333",
            "attendees": [],
            "creator_id": "1",
            "assignee_id": "1"
        },
        {
            "id": "128",
            "title": "2025 Annual Summary Meeting",
            "tag": "Meeting",
            "priority": "Low",
            "start_time": "2025-12-30T12:30+08:00",
            "end_time": "2025-12-30T14:30+08:00",
            "repeat": null,
            "description": "let's talk about Eva R&D plan.",
            "attendees": [],
            "creator_id": "1",
            "assignee_id": "1"
        }
    ]
}
```

2. 添加用户日程
```
curl --location 'https://dev.slfuture.cn/eva/api/mcp/calendar/events' \
--header 'Content-Type: text/plain' \
--header 'Eva-Token: 232' \
--data-raw '{
	"user_id": "1",
	"title": "2025 Annual Summary Meeting",
	"tag": "Meeting",
	"start_time": "2025-12-30T12:30:00",
	"end_time": "2025-12-30T14:30:00",
	"repeat": "Never",
	"priority": "Low",
	"description": "let'\''s talk about Eva R&D plan.",
	"attendees": ["sovranliu@aliyun.com"],
	"reminders": [{
		"minutes_before": 15,
		"method": "notification"
	}]
}'
```
```
{
	"user_id": "1",
	"title": "2025 Annual Summary Meeting",
	"tag": "Meeting",
	"start_time": "2025-12-30T12:30:00",
	"end_time": "2025-12-30T14:30:00",
	"repeat": "Never",
	"priority": "Low",
	"description": "let's talk about Eva R&D plan.",
	"attendees": ["sovranliu@aliyun.com"],
	"reminders": [{
		"minutes_before": 15,
		"method": "notification"
	}]
}
```

3. 修改用户日程
```
curl --location --request PUT 'https://dev.slfuture.cn/eva/api/mcp/calendar/events/128' \
--header 'Content-Type: text/plain' \
--header 'Eva-Token: 232' \
--data-raw '{
	"user_id": "1",
	"title": "2025 Annual Summary Meeting II",
	"tag": "Meeting",
	"start_time": "2025-12-30T12:30:00",
	"end_time": "2025-12-30T14:30:00",
	"repeat": "Never",
	"priority": "High",
	"description": "let'\''s talk about Eva R&D plan.",
	"attendees": ["sovranliu@aliyun.com"],
	"reminders": [{
		"minutes_before": 15,
		"method": "notification"
	}]
}'
```
```
{
    "code": 0,
    "msg": null,
    "data": null
}
```

4. 删除用户日程
```
curl --location --request DELETE 'https://dev.slfuture.cn/eva/api/mcp/calendar/events/128' \
--header 'Eva-Token: 232'
```
```
{
    "code": 0,
    "msg": null,
    "data": null
}
```
