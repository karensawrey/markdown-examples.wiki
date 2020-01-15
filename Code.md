## Looks like code (not code)
You can mark something as `inline code` or highlight something like `base64` or `iOS`.        

    Put 4 spaces in the beginning of a new line to put the text inside a code block (like this one).    

```
Or add a a fenced block
```    

```python
if you use code 
you can specify the language
then it will be properly highlighted
if that is a proper language
```

## Finally, a valid piece of code in Go     
```golang
import "github.com/examplerepository/exampleapp/goapp/keys"

/* or keys.KEYTYPE_RSA */
keyPair, err := keys.New(keys.KEYTYPE_EC)
priv := keyPair.Private
pub := keyPair.Public
```