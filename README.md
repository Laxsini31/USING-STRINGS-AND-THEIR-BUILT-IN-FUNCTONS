text = "Hello Python World!"
print("Length:",len(text))
print("Uppercase:",text.upper())
print("Lowercase:",text.lower())
print("Trimmed:",text.strip())
print("Replaced 'Python' with 'Progtramming':",text.replace("Python:","Programming"))
print("Count of 'o':",text.count("o"))
print("Start with 'Hello':",text.strip().startswith("Hello"))
print("End with 'World':",text.strip().endswith("World"))
words = text.strip().split()
print("Words:",words)
print("Joined with'-':",'-'.join(words))

OUTPUT:
Length: 19
Uppercase: HELLO PYTHON WORLD!
Lowercase: hello python world!
Trimmed: Hello Python World!
Replaced 'Python' with 'Programming': Hello Python World!
Count of 'o': 3
Start with 'Hello': True
End with 'World': False
Words: ['Hello', 'Python', 'World!']
Joined with'-': Hello-Python-World!

