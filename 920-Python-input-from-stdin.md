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

Here's how to create some binary data in python:
```python
with open("mystuff.bindata", "wb") as f:
    f.write(bytes(range(65,150)))

```