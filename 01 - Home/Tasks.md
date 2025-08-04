## Do Today
```dataview
TASK
WHERE !completed AND (due <= date(today))
``` 
## Do Next 
*This doesn't show task without due-date*
```dataview
TASK
WHERE !completed
  AND ((due >= date(today)
  AND due <= date(today) + dur(7 days))
  OR priority >= high)
SORT priority, due
``` 
***
# Recently added
```dataview
TASK 
WHERE !completed AND file.mtime >= date(today) - dur(3 day) 
SORT file.mtime Desc
```
***
# All tasks

## In-completed
```dataview
TASK
WHERE !completed
```
## Completed
```dataview
TASK
WHERE completed
```

```tasks

```
