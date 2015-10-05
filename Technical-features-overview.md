* ### Advanced REST API, published with Swagger ([http://cloudstreetmarket.com/api/index.html](http://cloudstreetmarket.com/api/index.html))
* Hypermedia / HATEOAS implementation

Here is an example of a JSON response to a request for a Facebook stock.
![](https://raw.githubusercontent.com/alex-bretet/cloudstreetmarket.com/master/cloudstreetmarket-parent/cloudstreetmarket-webapp/src/main/webapp/img/screenshots/hateoas.png)

As you can see a Stock resource comes with a few links to other resources. Doing this, empowers the client(s) in several ways from self-orientations in the API to the ability to develop their own client-interfaces.

* ### Single page application managed with AngularJS. Through an extensive use of AngularJS routes, the number of page-reload are limited to session management. Most of the request are handled asynchronously offering benefits to mobile interfaces (a lot of UI improvements are still expected!)

* ### WebSockets (broadcast and private messaging with RabbitMQ)
On the landing page, the Websockets are public and used to broadcast community activities.
In the stock search screens, Websockets are private (and queues are created temporarily in RabbitMQ)
![](https://raw.githubusercontent.com/alex-bretet/cloudstreetmarket.com/master/cloudstreetmarket-parent/cloudstreetmarket-webapp/src/main/webapp/img/screenshots/websocket_lp.png)

* ### OAuth2 support
* ### Scalable session management with Redis Server