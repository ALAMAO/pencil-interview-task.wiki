# Overview
Our API can be accessed through http://localhost:8000.

# Image
## [POST] Processing Images
```
http
```

## [GET] Getting Images
``` 
http://localhost:8000/image/get
```

### Return Value
Returns an array of Image objects. If there are any bounding boxes linked to the image, it will be returned as well within the image.
```
{
    [
        'id': '123',
        'file': 'static/images/123.jpg',
        'height': '300.0',
        'width': '400.0',
        'boxes': [
            'id': 1,
            'x': 0.1,
            'y': 0.2,
            'height': 0.5,
            'width': 0.2,
            'label': 'cat'
            'probability': 0.99
        ]
    ]
}
``` 

### Filtering
Filters can be applied through query parameters. Valid filters would be any of the following:
- `id`
- `file`
- `width`
- `height`
A sample would be:
```
http://localhost:8000/image/get?id=123
```