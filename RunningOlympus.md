Olympus is a browser-based application. You run the Olympus server on one computer and any number of computers on the same network can access the interface through their web browsers.

**IMPORTANT!** Olmpus includes minimal security features at this time. Olympus should be run on a single computer or isolated local network. Running Olympus in the cloud or on an internet-connected network may expose your tournament to external tampering.


# 1. Start Server

How to start the server depends on your installation method. Refer back to the [Installation](wiki/Installation.md) page for details.

# 2. Open Control Page

Once the server is running, you can reach the web interface by going to http://localhost:8080/. This will take you to the Olympus control page.

Along the top of the page are the navigation links. These take you to different views within Olympus. The "Home" link will take you back to the control page.

You can open any Olympus page from another computer by replacing "localhost" in the URL above with the IP address of the server computer. Note that firewall settings on your computer may need to be adjusted to allow other computers to reach the server software.

# 3. Load Game Definition

Several features within Olympus depend on knowledge of the FLL game. This is provided by a game definition file. Multiple game definitions are distributed with Olympus. Choose the one you need with the "Game Definition" drop down on the left side of the control page.
