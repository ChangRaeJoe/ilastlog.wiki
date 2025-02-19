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
### CommonJS
```
const { ilastlog } = require("ilastlog");
ilastlog(["text1", "text2"])
```
### ES Modules
```
import {ilastlog} from 'ilastlog'
ilastlog(["text1", "text2"])
```