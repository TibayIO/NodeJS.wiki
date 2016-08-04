1. Connect to:
 ```
 host: api.tibay.io
 port: 12673
 ```

1. Send JSON encoded authorization string:
 ```
 {
     key: '[your network key here]',
     pass: '[your network password here]',
     protocol: 1
 }
 ```
 Additionaly you may end message with !-EOF-!, so it will looks like:
 ```
 {key:'[your network key here]',pass:'[your network password here]',protocol:1}!-EOF-!
 ```

3. If you get bellow string, you are authorized:
 ```
 {"ret":"Hellno!"}!-EOF-!
 ```
4. You can now send and receive messages.
