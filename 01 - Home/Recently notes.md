# Recently notes

```dataview
TABLE file.name, file.mtime as "Last Modified"
WHERE file.mtime >= date(today) - dur(14 days)
SORT file.mtime DESC
```
