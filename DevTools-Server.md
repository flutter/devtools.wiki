The DevTools server provides both file serving and API serving for DevTools.  It's written with [package:shelf](http://pub.dartlang.org/packages/shelf).

## API

The [ServerApi] class serves all calls to the server on '/api'.

### Pinging APIs

For HTTP GET apis, you can try them out directly from your browser. For example, when serving DevTools from localhost:9100, you can test a hypothetical '/api/echo' call with 'localhost:9100/api/echo'.

To POST to the server, you can use a Python interpreter:

```
import requests
requests.post('http://127.0.0.1:9100/api/logScreenView', json={'screen': 'inspector'})
```