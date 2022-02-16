Oracle JET has a neat and clean folder structure.

<pre>
├── scripts
|       ├── config
|              ├── oraclejet-build.js     # User can configure the build tasks here
|              ├── oraclejet-serve.js     # Server tasks are here       
|       ├── Hooks                         # The folder has a set of js files afterbuild, afterserve, beforeserve etc.
| 
├── staged-themes                         # This is the folder populated by OJET
|
├──  web                                  # Deployable file /header
|   
├── docs                    # Documentation files (alternatively `doc`)
│   ├── TOC.md              # Table of contents
│   ├── faq.md              # Frequently asked questions
│   ├── misc.md             # Miscellaneous information
│   ├── usage.md            # Getting started guide
│   └── ...                 # etc.
└── package.json                                 # used for managing dependencies
</pre>


## Notes
* In `package.jso`n we will notice `private=true` that means npm will refuse to publish it
* When we issue a `serve`command, it builds & then loads on memory
