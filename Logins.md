If users generate (or use their existing) PGP key, and provide this to the website on registration, the server will store this.

The authentication scheme would go something like this:

 - The Client requests access to the website.
 - The Server generates a random text `s` and sends it to the Client.
 - The Client generates a random text `c`.
 - The Client merges `s` and `c`, signs it, and sends it back to the Server along with `c`.
 - The Server merges `s` and `c`, and verifies the signature against it.
 - If the digests match, the access token it sent to the Client.

The reason for the Client generating c is to prevent the server from exploiting the Client by having it sign arbitrary text.

The reason for the Server generating s is to prevent the Client from re-using previous authentications or using signed messages from somebody the Client is trying to impersonate.