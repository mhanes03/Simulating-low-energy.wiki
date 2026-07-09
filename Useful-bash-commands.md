## Miscellaneous useful commands 

### Checking if a directory exists 

The command below checks if a directory already exists, this way you don't get an error screaming that it already exists if you try to make the same directory. The bit after then makes the directory if it doesn't exist. 

```bash 
[ ! -d zntuples ] && mkdir zntuples && mv Z* zntuples
```

### Picking out values from a file (awk!)

This picks out all energy values less than or equal to 500 eV and puts these into a new file 

```bash
awk '((($4**2)+($5**2)+($6**2))/(2*105.66)) <= 5E-4' Z-10.txt > Z-10_less_500.txt
```

This removes the T that is in a transmit file in the first column and removes the white space that is also there

```bash
awk '{OFS=" " ; $1=""; gsub(/[[:space:]]+/, " "); print $0}' TRANSMIT.txt > new_TRANSMIT.txt
```

### Ordering values 

This orders the lines of the file by the fifth column 

```bash
sort -k 5n P$i.txt > Paschen$i.txt 
```