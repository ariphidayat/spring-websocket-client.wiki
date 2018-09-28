
## **Standard (Spring) Java WebSocket Client**

```
public static  void main(String[] args) throws Exception {
    WebSocketClient client = new StandardWebSocketClient();
    client.doHandshake(new AbstractWebSocketHandler() {

        @Override
        public  void handleMessage(WebSocketSession session, WebSocketMessage<?> message) throws Exception {
            System.out.println(message.getPayload());
        }
    }, "ws://host/socket?token=blabla");

    System.in.read();
}
```