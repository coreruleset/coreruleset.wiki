# Change version in CRS

This page describes how can you change the version strings in CRS rules.

## Goals

The problem is change the version string in CRS rules isn't trivial. Version string used for mark all rule by the `ver` action, mark the whole file in a comment, or mark the rule set with `SecComponentSignature`. Few examples:

* in a rule: `SecRule ARGS "foo" "id:1,phase:1,ver:'OWASP_CRS/3.3.0',pass"`
* comment: `# OWASP ModSecurity Core Rule Set ver.3.3.0`
* config directive: `SecComponentSignature "OWASP_CRS/3.3.0"`

There are many other pattern which look-a-like version string, but that isn't it.

The main task is replace only the real version strings by the new one.

The Python script below helps to do that on the whole rule set or any unique file.

## Prerequisites

* Python3 interpreter
* [msc_pyparser](https://github.com/digitalwave/msc_pyparser)
* CRS rule set

You can install the `msc_pyparser` through PIP - that's the recommended method, see the [instructions](https://github.com/digitalwave/msc_pyparser#installing-using-pip3).

If you already have this package, don't forget to update it before you start the work:

```bash
python3 -m pip install --upgrade msc_pyparser
```

## Usage

First, grab the script below, save as a local file, set the permissions and execute flag:

```bash
$ chmod u+x crs_change_ver.py
```

The script expects three mandatory and one optional arguments:

* input file or directory
* output **directory**
* version string for `ver` actions and `SecComponentSignature` - these are always the same
* and optionally, the version string for comments

Please note that the input can be a single file (eg. 'coreruleset/rules/REQUEST-901-INITIALIZATION.conf' or a directory with meta name, eg 'coreruleset/rules/*.conf'. Also note that the output argument is always a **directory** where the script puts the transformed file or files.

### Run the script

Consider you want to change only the `ver` and `SecComponentSignature` values by a new one, eg: `OWASP_CRS/3.4.0-dev`. The current value is `OWASP_CRS/3.3.0`. The next command will solve this:

```bash
mkdir /path/to/coreruleset/rules_new
$ ./crs_change_ver.py "/path/to/coreruleset/rules/*.conf" /path/to/coreruleset/rules_new "OWASP_CRS/3.4.0-dev"
Working with file: /path/to/coreruleset/rules/REQUEST-903.9005-CPANEL-EXCLUSION-RULES.conf
Working with file: /path/to/coreruleset/rules/REQUEST-903.9008-PHPMYADMIN-EXCLUSION-RULES.conf
...
Working with file: /path/to/coreruleset/rules/REQUEST-930-APPLICATION-ATTACK-LFI.conf
Working with file: /path/to/coreruleset/rules/REQUEST-912-DOS-PROTECTION.conf
```

The new files will placed under the `/path/to/coreruleset/rules_new`, now make a diff:

```bash
$ for f in `ls -1 /path/to/coreruleset/rules/*.conf`; do b=`basename ${f}`; diff ${f} /path/to/coreruleset/rules_new/${b}; done
28c28
< SecComponentSignature "OWASP_CRS/3.3.0"
---
> SecComponentSignature "OWASP_CRS/3.4.0-dev"
61c61
<     ver:'OWASP_CRS/3.3.0',\
---
>     ver:'OWASP_CRS/3.4.0-dev',\
79c79
<     ver:'OWASP_CRS/3.3.0',\
---
>     ver:'OWASP_CRS/3.4.0-dev',\
...
```

As you can see, the comments have been left untouched.

In the next example, we can replace them too:

```bash
$ ./crs_change_ver.py "/path/to/coreruleset/rules/*.conf" /path/to/coreruleset/rules_new "OWASP_CRS/3.4.0-dev" "3.4.0-dev"
Working with file: /path/to/coreruleset/rules/REQUEST-903.9005-CPANEL-EXCLUSION-RULES.conf
Working with file: /path/to/coreruleset/rules/REQUEST-903.9008-PHPMYADMIN-EXCLUSION-RULES.conf
...
Working with file: /path/to/coreruleset/rules/REQUEST-930-APPLICATION-ATTACK-LFI.conf
Working with file: /path/to/coreruleset/rules/REQUEST-912-DOS-PROTECTION.conf
```

Run the diff again:

```bash
$ for f in `ls -1 /path/to/coreruleset/rules/*.conf`; do b=`basename ${f}`; diff ${f} /path/to/coreruleset/rules_new/${b}; done
2c2
< # OWASP ModSecurity Core Rule Set ver.3.3.0
---
> # OWASP ModSecurity Core Rule Set ver.3.4.0-dev
28c28
< SecComponentSignature "OWASP_CRS/3.3.0"
---
> SecComponentSignature "OWASP_CRS/3.4.0-dev"
61c61
<     ver:'OWASP_CRS/3.3.0',\
---
>     ver:'OWASP_CRS/3.4.0-dev',\
79c79
<     ver:'OWASP_CRS/3.3.0',\
---
>     ver:'OWASP_CRS/3.4.0-dev',\
...
```

As you can see, the version string at the end of comment line has changed in line 2.

## Python script

```python
#!/usr/bin/python3

import sys
import glob
import msc_pyparser
import os.path
import re

class FileTransform(object):
    def __init__(self, data):
        self.data        = data
        self.cverpatt    = "ver\.\d+\.\d+\.\d+$"
        self.re_cverpatt = re.compile(self.cverpatt)

    def change_version(self, version, cversion):
        # iterate through AST items
        # self.data: the parsed structure
        for d in self.data:
            # id the item has 'actions' then we can check the 'ver' key
            if "actions" in d:
                aidx = 0
                while aidx < len(d['actions']):
                    a = d['actions'][aidx]
                    # if we found one, replace the value
                    if a['act_name'] == "ver":
                        a['act_arg'] = version
                    aidx += 1
            else:
                # replace SecComponentSignature by same version string
                if d['type'].lower() == "seccomponentsignature":
                    d['arguments'][0]['argument'] = version

                # repace the versions in comments if cversion exists
                if cversion is not None:
                    if d['type'].lower() == "comment" and self.re_cverpatt.search(d['argument']):
                        d['argument'] = re.sub(self.cverpatt, "ver.%s" % (cversion), d['argument'])

class FileHandler(object):
    def __init__(self, **kwargs):
        for key, value in kwargs.items():
            setattr(self, key, value)
        if not hasattr(self, 'cversion'):
            self.cversion = None

        self.output = self.output.rstrip("/") + "/"

        # iterate throught the list of files
        for f in glob.glob(self.input):
            print(f"Working with file: %s" % (f))
            # read the file content
            try:
                with open(f) as file:
                    data = file.read()
            except:
                print("Exception catched - ", sys.exc_info())
                sys.exit(1)

            # build AST from content
            try:
                mparser = msc_pyparser.MSCParser()
                mparser.parser.parse(data)
            except:
                print(sys.exc_info()[1])
                sys.exit(1)

            # change version and comment version if exists
            try:
                t = FileTransform(mparser.configlines)
                t.change_version(self.version, self.cversion)
            except:
                print(sys.exc_info()[1])
                sys.exit(1)

            # save the new file
            try:
                mwriter = msc_pyparser.MSCWriter(mparser.configlines)
                output = os.path.join(self.output, os.path.basename(f).lstrip("/"))
                with open(output, "w") as file:
                    mwriter.generate()
                    # add extra new line at the end of file
                    mwriter.output.append("")
                    file.write("\n".join(mwriter.output))
            except:
                print("Exception catched - ", sys.exc_info())
                sys.exit(1)

if len(sys.argv) < 4:
    print("Argument missing!")
    print("Use: %s rule.conf /path/to/output/directory version" % sys.argv[0])
    print("     %s /path/to/rules/*.conf /path/to/output/directory version [comment_version]" % sys.argv[0])
    sys.exit(1)

args = {
    'input'   : sys.argv[1],
    'output'  : sys.argv[2],
    'version' : sys.argv[3]
}

if len(sys.argv) > 4:
    args['cversion'] = sys.argv[4]

fh = FileHandler(**args)


```
