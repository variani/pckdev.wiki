# Build

- Windows: https://www.biostat.wisc.edu/~kbroman/Rintro/Rwinpack.html

## Build binary files

- Windows: http://win-builder.r-project.org/
    
# Fix errors 

## Error: non-ascci symbols

```
tools::showNonASCII(readLines("man/cpc.Rd"))
```

## no visible binding for global variable

```
a=b=NULL
```

via http://stackoverflow.com/a/8096882/551589