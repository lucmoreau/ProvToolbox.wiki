# provconvert HOWTO

## How to convert a PROV-N file (extension .provn) to Turtle (extension .ttl)

```
provconvert -infile file1.provn -outfile file1.ttl
```
## How to convert a PROV-N file (some extension other than .provn) to Turtle (some extension other than .ttl)

```
provconvert -infile file1.txt -informat provn -outfile file1.turtle -outformat ttl
```

## How to compare two files

```
provconvert -infile file1.provn -compare file2.ttl -outcompare diff.txt

```
