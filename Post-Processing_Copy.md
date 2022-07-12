```json
{
    "type": "copy",
    "from": "first/path",
    "to": "second/path"
}
```

This post processing pass is simple: Copy files inside ``from`` to ``to``. If ``from`` points to a single file, the file will be copied as ``to``:

```json
{
    "type": "copy", "from": "file1.txt", "to": "file2.txt"
}
```

If it points toward a folder, it will try to copy all files inside ``from`` to ``to``:

```json
{
    "type": "copy", "from": "folder1", "to": "folder2"
}
```
