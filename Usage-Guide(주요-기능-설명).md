## CLI (using node)
### help
```bash
$ ilastlog -h
Usage: ilastlog [options] [argText]

Description:

Arguments:
  argText                      input data (default: "")

Options:
  -v, --version                current version
  --hint <hint>                To find out per line (default: "(login:session): session open")
  -d, --delimiter <delimiter>  sentences added delimiter before stdout (default: "~")
  -h, --help                   display help for command
```
### basic usage
```
$ cat /var/log/auth.log | ilastlog
```

## API
### Desc
ilastlog(textArr, option)
TextArr: Arr<String>                           You must import and insert the /var/log/auth.log file.
Option: {delimiter:string, hint:string}        Optional. the delimiter is used to output. the hint is used to find matching string.

### CommonJS
```
const { ilastlog } = require("ilastlog");
const textArr = ['text', 'text']
const option = {delimiter:',', hint:''}
ilastlog(textArr, option)
```
### ES Modules
```
import {ilastlog} from 'ilastlog'
const textArr = ['text', 'text']
const option = { hint:''}
ilastlog(["text1", "text2"], option)
```