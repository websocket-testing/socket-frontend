# Minimal Chat

A modern, minimal web chat UI supporting both Javalin WebSocket and Spring Boot SockJS/STOMP servers.

---

## Features

- **Switch server:** Easily switch between Javalin and Spring servers using radio buttons in the header.
- **Group chat:** Join any group by entering a group ID.
- **User name:** Set your display name for the chat.
- **Responsive UI:** Clean, modern, and mobile-friendly.
- **Message bubbles:** Your messages are right-aligned (blue), others are left-aligned (gray).
- **Timestamps:** Each message shows the time it was sent.
- **Auto-scroll:** Chat always scrolls to the latest message.

---

## How to Use

### 1. Start Your Backend Server

- **Javalin:**  
  Start your Javalin WebSocket server at  
  `ws://localhost:7070/chat/{groupId}`  
  The server should send and receive JSON messages.

- **Spring Boot:**  
  Start your Spring Boot server with SockJS/STOMP at  
  `http://localhost:8080/ws`  
  The server should accept messages at `/app/chat/{groupId}` and broadcast to `/topic/{groupId}`.

### 2. Open the Chat UI

- Open `index.html` in your browser.

### 3. Pick a Server

- Use the radio buttons in the top right to select either **Javalin** or **Spring**.
- By default, **Javalin** is selected.

### 4. Enter Your Name and Group ID

- Fill in the "Your Name" and "Group ID" fields.

### 5. Click Connect

- You will join the group chat.
- Messages will appear in the chat area.
- Type a message and press Enter or click Send.

### 6. Switching Servers

- You can switch between Javalin and Spring at any time using the radio buttons.
- You must reconnect after switching.

---

## Backend Requirements

### Javalin

- Accepts WebSocket connections at `/chat/{groupId}`.
- Sends and receives JSON messages:
  ```json
  {
    "name": "yourName",
    "groupId": "yourGroupId",
    "message": "Hello",
    "time": 1755844189343
  }
  ```

### Spring Boot

- WebSocket endpoint at `/ws` with SockJS and STOMP enabled.
- Accepts messages at `/app/chat/{groupId}`.
- Broadcasts to `/topic/{groupId}`.
- Example message:
  ```json
  {
    "groupId": "yourGroupId",
    "name": "yourName",
    "content": "Hello",
    "time": 1755844189343
  }
  ```

#### Example Spring WebSocket Config

```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {
    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").setAllowedOriginPatterns("*").withSockJS();
    }
    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableSimpleBroker("/topic");
        registry.setApplicationDestinationPrefixes("/app");
    }
}
```

#### Example Spring Controller

```java
@Controller
public class ChatController {
    private final SimpMessagingTemplate messagingTemplate;
    public ChatController(SimpMessagingTemplate messagingTemplate) {
        this.messagingTemplate = messagingTemplate;
    }
    @MessageMapping("/chat/{groupId}")
    public void send(@DestinationVariable String groupId, @Payload ChatMessage chatMessage) {
        messagingTemplate.convertAndSend("/topic/" + groupId, chatMessage);
    }
}
```

---

## UI Overview

- **Header:** Shows app name and lets you pick the active server.
- **Input fields:** Enter your name and group ID, then connect.
- **Chat area:** Shows all messages for the group, with sender and time.
- **Message input:** Type and send messages.

---

## Troubleshooting

- **Cannot connect:**  
  Make sure your backend server is running and accessible at the correct URL and port.
- **Spring connection error:**  
  Ensure CORS is allowed and `/ws` endpoint is registered with SockJS.
- **Messages not showing:**  
  Check that your backend sends messages in the expected JSON format.

---

## License