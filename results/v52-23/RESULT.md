# Cloud Result: v52-23

- status: **failed**
- finished: 2026-12-30T03:30:54+00:00
- duration: 0.06s
- files: 1

## Files
- `job.py` (10934 bytes)

## Log tail

```

[stderr]
Traceback (most recent call last):
  File "/home/runner/work/cloud-open-09/cloud-open-09/results/v52-23/job.py", line 199, in <module>
    SPEC = {"domain": "social_zhihu_hot", "category": "text", "base": "https://www.zhihu.com/api/v3/feed/topstory/hot-lists/total?limit=50", "kind": "json_path", "path": "data", "regex": {"id": "id", "title": "target.title", "summary": "detail_text", "url": "target.url"}, "fields": {}, "queries": ["hot"], "pages": 1, "cloud": true, "bot": false, "prefix": "", "opts": {}, "note": ""}
                                                                                                                                                                                                                                                                                                                                        ^^^^
NameError: name 'true' is not defined. Did you mean: 'True'?

```