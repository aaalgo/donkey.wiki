# How to run QBIC demo?

1. Build Donkey according to BUILD.
2. Prepare an input list file, which should be a 3-column text file separated by tab, each line containing the information of one image, like the following:

```
18      /scratch/demo/qbic/static/image/02/0/TB1l5.RHpXXXXaDXpXXXXXXXXXX_!!0-item_pic.jpg       {"thumb": "static/thumb/02/0/TB1l5.RHpXXXXaDXpXXXXXXXXXX_!!0-item_pic.jpg", "title": "\u827e\u683c ES U1 \u8170\u95f4\u7cfb\u5e26\u5bbd\u677e\u725b\u4ed4\u88e415032305941\u540a\u724c\u4ef7199\u5143"}
```

First column: image ID, which should be a string.
Second column: absolute image path.
Third column: a json with a "thumb" field.

Notes:
Donkey treats first and third column are arbitrary strings.  Currently the client use tab as delimiter, so tab should not appear in those strings.  However, if the thrift API is used, it's OK to have tabs in the strings.

3. Import 