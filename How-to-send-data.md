Just send JSON encoded data and all devices from your network will receive it.
You can send single text or objects, or even array of objects.
Example:
 ```
 This is an example
 ```

or:
 ```
 {
     toDevice: 123,
     message: 'Turn off light'
 }
 ```

or:
 ```
 [
     {
         toDevice: 123,
         message: 'Turn off light'
     },
     {
         toDevice: 321,
         message: 'Open gate'
     }
 ]
 ```



### WARNING!
If you use **!-EOF-!** string in your message, it will be automatically removed.