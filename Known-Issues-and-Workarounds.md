####A collection of known issues and workarounds

#####curl, client certificates and Mavericks+

Starting with OS X Mavericks, the Apple-supplied curl uses Apple's SecureTransport instead of OpenSSL for its support of server and client certificates. See: http://www.afp548.com/2013/11/18/coping-with-curl-on-mavericks/