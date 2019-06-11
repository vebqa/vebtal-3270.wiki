# Commands

| command         | target                            |value                          | description                  | 
| ----------------|-----------------------------------|-------------------------------|------------------------------|
| Open            | host=..;port=..;type=[opt];model=[opt];charset=[opt];debug=[true^false] | | open a telnet connection with the given options |
| KeyPress        |                                   | [key]                         | send a keypress signal       |
| _KeyPressAndWait_ (*) | timeout=n                         | [key]                         | send a keypress signal and wait for the screen being refreshed, specify the time to wait with the (optional) timeout property |
| _Pause_ (*)          | time in miliseconds               |                               | wait for some time...        |
| storeText       | label=text                   | name of variable to store in  | get some text from the screen|
| storeText       | row=x;col=y;length=n                   | name of variable to store in  | get some text from the screen|
| Type            | id=n                              | value                         | type a value into the screenfield with the given number |
| _TypePassword_ (*)    | id=n                              | value                         | type a password into the screenfield with the given number and mask the log output ||
| _VerifyAttribute_ (*) | text=string                       | xnn                           | verify the attribute of an textfield, identified by the given text |
| VerifyText      | row=x;col=y                       | text                          | verify that a given text is located at the given position |
| _WaitForText_ (*)    | row=x;col=y;timeout=n             | text                          | wait until a specified text is visible at the given location |
| _WaitForTextNotPresent_ (*) | row=x;col=y;timeout=n       | text                          | wait until a specified text is not visible at the given location anymore, setup timeout in miliseconds |

(*) in development

# Keys

The following key references can be used for commands like "keyPress". The brackets are needed to specify a key, so use [enter] to press the enter key.

| description    | reference   |
|----------------|-------------|
| Enter          | [enter]      |
| CLEAR	         | [clear]     |
| HELP           | [help]      |
| F3             | [f3]        |

