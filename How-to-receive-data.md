All data is JSON encoded and ended with **!-EOF-!** string.
Example:
 ```
 This is an example!-EOF-!
 ```
or:
 ```
 {toDevice:123,message:'Turn off light'}!-EOF-!
 ```

### Steps:
1. Remove **!-EOF-!** string from the end
1. Decode from JSON.

