### Mule Event

Extracting incoming message payload

![image](https://github.com/user-attachments/assets/037b38a7-565f-464e-a5bb-d629db153863)

### Logging a message payload

Create a function for logger

**Entire Payload**
`f(x) = #[payload]`

**Certain Json object within payload**
`#[payload.address] or #[payload.address.streetName]`

**Extract Headers**
`#[attributes.headers.'content-Type']`

**Extract Params**
Query  - `#[attributes.queryParams.action]` 
URI - `#[attributes.uriParams.action]` 

**Set and read variables**
use the set-variable pallet
Fetch it - `#[vars.variableName]` 





![image](https://github.com/user-attachments/assets/16b29a84-150a-4bef-b221-07b9ec6be2a7)





