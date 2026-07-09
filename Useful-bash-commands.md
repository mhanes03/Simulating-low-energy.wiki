## Miscellaneous useful commands 

## Checking if a directory exists 

The command below checks if a directory already exists, this way you don't get an error screaming that it already exists if you try to make the same directory. The bit after then makes the directory if it doesn't exist. 

```bash 
[ ! -d zntuples ] && mkdir zntuples && mv Z* zntuples
```

