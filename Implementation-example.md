# Instantiation
```java
package org.example.software;

import fr.horgeon.apiserver.HTTPServer;
import org.example.software.handlers.TestHandler;

import java.util.HashMap;
import java.util.Map;

public class Main {
	public static void main( String[] args ) throws Exception {
		Map<String, String> keys = new HashMap<String, String>();
		keys.put( "public","private" );

		HTTPServer server = new HTTPServer( 8000 );

		server.registerHandler( "/test", new TestHandler( "GET", "UTF-8", true ) );

		server.setKeys( keys );

		try {
			server.start();
		} catch( Exception e ) {
			System.err.println( e.getMessage() );
		}
	}
}
```

# Handler
```java
package org.example.software.handlers;


import com.sun.net.httpserver.HttpExchange;
import fr.horgeon.apiserver.HTTPHandler;
import org.apache.http.NameValuePair;

import java.io.IOException;
import java.util.List;

public class TestHandler extends HTTPHandler {
	public TestHandler( String method, String encoding, Boolean auth ) {
		super( method, encoding, auth );
	}

	@Override
	public void handleRequest( HttpExchange t, List<NameValuePair> query ) throws IOException {
		responseJSON( t, true, "Working!" );
	}
}
```