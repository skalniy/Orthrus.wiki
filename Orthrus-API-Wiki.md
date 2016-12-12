# API
## class *RouterController*
| Types |  |
| --- | --- |
| `error_handler_t`   | `std::function<void(std::exception&)>`  |

| Member function |  |
| --- | --- |
| `RouterController(std::string hostname, unsigned short local_port)`   | Create *Router* with specified hostname and port  |
| `RouterController(std::string hostname, unsigned short local_port, error_handler_t&& eh)` |  Create *Router* with specified hostname, port and error_handler  |
| *(destructor)* |  |
| `void set_error_handler(error_handler_t&& eh)` | sets the error handler for *RouterController*, *Router* and all *Peer*s |
| `Router& get_router()` | get *Router*'s reference |
| `void start()` | start chatroom |
| `void start()` | stop chatroom |


## class *Router*
| Types |  |
| --- | --- |
| `error_handler_t`   | `std::function<void(std::exception&)>`  |
| `read_msg_cb_t`   | `std::function<void(std::string nickname, std::string message)>`  |
| `send_t`   | `std::function<void(std::string message)>`  |

| Data members | |
| --- | --- |
| `const send_t send`   | send message  |

| Member function |  |
| --- | --- |
| `Router(std::shared_ptr<boost::asio::io_service> io_service, std::string hostname, unsigned short local_port)`   | Create *Router*  |
| `Router(std::shared_ptr<boost::asio::io_service> io_service, std::string hostname, unsigned short local_port, error_handler_t&)` |  Create *Router* with specified error_handler  |
| *(destructor)* |  |
| `void set_read_msg_cb(read_msg_cb_t&& cb)` | sets the callback for received message |
| `void set_error_handler(error_handler_t& eh)` | sets the error handler for *Router* and all *Peer*s |
| `Router& get_router()` | get *Router*'s reference |
| `void start()` | start *Router* |
| `void start()` | stop *Router* |
| `void connect(std::string address)` | connect to *Peer* |
| `void disconnect(std::string addr)` | disconnect from *Peer* |
| `void send_msg(std::string msg)` | send message to *Peer*s |


## class *Peer*
| Types |  |
| --- | --- |
| `error_handler_t`   | `std::function<void(std::exception&)>`  |
| `read_msg_cb_t`   | `std::function<void(std::string nickname, std::string message)>`  |
| `connection_handler_t`   | `std::function<void()>`  |

| Data members | |
| --- | --- |
| `error_handler_t error_handler`   | error handler  |
| `read_msg_cb_t read_msg_cb`  `   | read message callback  |
| `connection_handler_t connect_handler`   | connect callback  |
| `connection_handler_t disconnect_handler`   | disconnect callback |

| Member functions |  |
| --- | --- |
| `Peer(std::shared_ptr<boost::asio::ip::tcp::socket>)`   | Create *Peer* on specified socket  |
| `Peer(std::shared_ptr<boost::asio::ip::tcp::socket>, error_handler_t&)` |  Create *Peer* on specified socket with  error_handler  |
| *(destructor)* |  |
| `void set_read_msg_cb(read_msg_cb_t&& cb)` | sets the callback for received message |
| `void set_error_handler(error_handler_t& eh)` | sets the error handler for *Router* and all *Peer*s |
| `std::string get_nickname()` | get *Peer*'s nickname |
| `std::string get_remote_address()` | get *Peer*'s address |
| `std::shared_ptr<boost::asio::ip::tcp::socket> get_sock()` | get *Peer*'s socket |
| `void listen()` | start receiving messages from *Peer* |
| `void write(const std::string& msg)` | send message to *Peer* |