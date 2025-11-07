# Service Provider base class
All service providers are derived from this class.
The main server calls the [client handler](#handle_client) of this class, which then starts a new thread for the i-telex-protocol.
Then it calls the [client handler of the sub class](#doHandleClient), which then communicate with the calling teletype.

## Methods
### for use in subclass
#### ```doHandleClient()```
This function is called from the client handler of the base provider.
In a derived class, this will be the place your code goes in.
(For more, see the [example](TxS_Example).)

#### ```is_running() -> bool```
Sometimes you need while loops. Especially if you are waiting for input from the calling teletype, you need to put in ```self.is_running()``` to the expressions of the while loop, because it is possible, that the connection is closed and you would still wait for more input.
In most times you would use predefined input-functions to get an input from the teletype. In these functions will be an exception raised if the connection is closed. So you don't need to pull ```is_running()``` everytime.
But: Be aware of this problem. I would recommend to test each while-loop what happens if you close the connection at client side.

#### ```send(s: str) -> None```
With this function you can send data to the calling teletype.  
Please not that not all characters can be printed by teletype. It is your responsibility to escape these characters.

#### ```clearInputBuffer() -> None```
In some cases it could be interesting to clear the input buffer. For example if the users input and the questioned inputs are not synchronized anymore. (This can happen if something goes wrong, you didn't read the inputs, which are confirmed with ```\n``` and next time you want to get an input (getInput) you only would read an old input while the user may added a new input on top of the line. Normally this should not happen. But there are many more possibilities for a teletype out there, so maybe this will be practical at some time.)

#### ```getinputLen() -> int```
Returns the size of the receive buffer.
#### ```getOutputLen() -> int```
Returns the size of the transmit buffer.  
(Does **not** equal the count of characters the calling teletype has still to print!
The size of the output buffer can be 0 while the printer has to print some characters.)

#### ```getLastBuZiMode() -> str```
While receiving characters the mode of letters and other chars are observed.
This is to put the calling teletype back to the last sent mode after sending it a message from us.
Returns ```'<'``` for letters and ```'>'``` for other characters.
(This can then be added to the output.)

#### ```requestWRU() -> str```
This function requests the WRU-id of the calling teletype.
It waits for input. If there comes no more input for at least 1s, it is assumed that the WRU-id is read in completely.

#### ```getInput(prompt,end) -> str```
With this function you can get an input from calling teletype.
Empty strings as input are not allowed.  
(Maybe I can fix this later.)

#### ```getInputOption(validOptions, prompt, end) -> str```
In menus it appears more often that you want to offer some options to the user.
With this function, only the valid options are allowed as an input.
With the last update the user don't need to type the whole option string.
If the input is distinct, it is accepted and this function will return the chosen option.

#### ```recvChar(returnWRU = False) -> str```
This function receives a character from the teletype and returns it.
In case of WRU-character:
If ```ignoreWRU``` is not set, the WRU-id of this service is responded automatically. You don't need to handle it.
**TODO**: Don't return empty strings. In this case, wait for the next input.

#### ```recvUntil(stop: str) -> str,str```
This function receives a string until the defined stop-string occurs.
Both are returned.

#### ```recvCorrLine(cancelStr = 'xxx', onlyAtEnd = True) -> str```
With this function it is possible to reset an input. e.g. you had a typo in your input.
When correction is done, this function returns an empty string.

#### ```recvFile(stop = '(eof)')```
With this function you can input a multiline input.

### internal
These methods are used internal. They are described here for a better understanding.

#### ```handle_client()```
This is called by the main server routine after accepting the connection.
It self creates a thread for the [i-telex-protocol routine](#handle_client_conn) and
tries to run the [client handler of the sub class](#doHandleClient).
Any exception raised in the subclass will be caught here at the latest, so the connection
can come to an end cleanly and the subproccess can finish its job.

#### ```handle_client_conn()```
This function runs as a thread.  
It speaks the i-telex protocol to the calling teletype.