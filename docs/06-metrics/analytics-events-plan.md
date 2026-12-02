# Analytics Events

| Event | When fired | Properties |
|-------|------------|------------|
| app_open | App launch | user_id, device, version |
| signup | New account | method (otp/google) |
| login | Login success | method |
| video_upload_start | Upload begins | size, duration |
| video_upload_complete | Upload success | post_id, duration |
| video_view | Video plays >1s | post_id, watch_ms, source |
| video_complete | Watched 95% | post_id, watch_ms |
| video_skip | Swipe <1s | post_id, skip_at_ms |
| like | Like tapped | post_id |
| comment | Comment posted | post_id, length |
| share | Share tapped | post_id, destination |
| follow | Follow tapped | followee_id |
| search | Search submitted | query, results_count |
| notification_open | Push tapped | type, entity_id |
