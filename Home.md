Lehrmarktplatz protocol
=======================

This is the documentation page for the protocol of the Lehrmarktplatz plugin in Stud.IP. The protocols main aim is to federate learning-material from any learning-management-system (LMS) to any other one. In our use-case we have Stud.IPs, but also other LMS like moodle can implement this protocol to adapt the marketplace for learning-materials from Stud.IP.

## Connecting to the network

The Lehrmarktplatz is a network of multiple nodes. Each one shares its documents with the other nodes. When a new node is entering the network, it first needs contact to any other node.

When you install the plugin at Stud.IP you need to go to the page "admin" -> "system" -> "Lehrmarktplatz", at which you can decide a starting-node to fetch alle necessary information from. But you can also add another starting-point. A good URL is for example `https://develop.studip.de/studip/plugins.php/lehrmarktplatz/`. 

After adding a first node, the LMS should ask the endpoint `fetch_known_hosts` from the newly added server. It does that by adding "fetch_known_hosts" to the URL of the host. For example it would ask `https://develop.studip.de/studip/plugins.php/lehrmarktplatz/fetch_known_hosts`.

#### Endpoint 1:
**`fetch_known_hosts`** : returns a list of known hosts in the following format (JSON).
@GET `from` : You can append a GET-parameter `from` to the URL of this request so that the node you are asking knows where it can find you. When you do this, it is likely that you faster become a full member of the Lehrmarktplatz-network.

     {
          "hosts": [
               {
                   "name": "Developer Board",
                   "url": "https://develop.studip.de/studip/plugins.php/lehrmarktplatz/fetch_known_hosts"
               },
               ...
          ]
     }

## Fetching public keys

After that the new node has a lot of URLs. But from any server of the network it also needs a public key, so that it can identify information from one node. If we don't have exchanged public keys any server could mimic the identity of any server in the network. With exchanged public keys each server can sign requests so that the other knows the requests comes exactly from the server that pretends to be the server. The public add integrity, reliability and trust to our network.

#### Endpoint 2:
**`fetch_public_host_key`** : returns the public key and names of the server.

    {
        "name": "Developer-Board",                        //any name
        "public_key": "-----BEGIN PUBLIC KEY----- ....",  //public key in format PKCS1
        "url": "",                                        //URL of the endpoints of this server with trailing slash "/".
        "index_server": 1                                 //1 or "1" if this server is an index-server, else 0 or "0"
    }

