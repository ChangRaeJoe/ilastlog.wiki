## Installation
```bash
$ cd your_project
$ npm install --global ilastlog
```

## Usage

ilastlog [options] [argText]

### CLI (using Shell)

    $ #  Not supported yet.   #

### CLI (using Node)

    $ ilastlog -h
    $ cat /var/log/auth.log | ilastlog

### API

    const { ilastlog } = require("./ilastlogAPI");
    const sampleTexts = ["text1", "text2"]
    ilastlog(sampleTexts);


