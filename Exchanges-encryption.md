## Exchanges encryption

When you login to NearOS, you can see a checkbox which ask you if you want to encrypt exchanges.<br />
By default, this checkbox is checked, excepted if the URL starts by "https://". I will explain that later.<br />

If you DON'T check this checkbox, when you ask server about a file, for example, or when you save a file, the data are send as is.<br />
But if you check it, there were be encrypted. If a hacker intercepts communications between you and the server, he will not be able to now what your are sending to the server and what the server is saying to you.

## Explanations

If you decide to encrypt communications and check the checkbox, when you click on the "Login" button, NearOS generate an AES-256 bytes key.<br />
The key is crypted with a public RSA-4096 bytes key, and sent to the server with your username and password.<br />
The server decrypt the AES key with his private RSA key, and store it in the session.<br />
Then, when you send a message to the server (to request a file, for example), the request is crypted the AES key. When the server responding to you, he does the same thing.<br />
Only NearOS and the server know this key, and no malicious application can get it.<br />
So, even if an application try to send a malicious request to the server to get all of your files, the server will returns an error because the request wasn't crypted with the correct AES key !