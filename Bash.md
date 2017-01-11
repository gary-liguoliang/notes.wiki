## vi

**search and count result**
```bash
:%s/Screenshot//gn
```

## sed

**remove lines contains string&&
```bash
sed '/Screenshot/, /^/d' report.html  > reprot.without.screen.html
```