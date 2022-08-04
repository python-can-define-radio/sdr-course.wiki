If it's text, you can just use `input()`. Example:

```python
## this file is called dostuff.py.
firstline = input()
secondline = input()
print("first:", firstline)
print("second:", secondline)
```

Then run  
`cat fileWithTwoLines.txt > python3 dostuff.py`

I haven't done binary reading from stdin yet.