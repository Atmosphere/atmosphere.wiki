# Getting Started with Quarkus

Build a real-time chat application with Atmosphere and Quarkus 3.21+.

## Prerequisites

- JDK 21+
- Maven 3.9+

## 1. Create the Project

```xml
<properties>
    <quarkus.version>3.31.3</quarkus.version>
    <maven.compiler.release>21</maven.compiler.release>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.quarkus</groupId>
            <artifactId>quarkus-bom</artifactId>
            <version>${quarkus.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.atmosphere</groupId>
        <artifactId>atmosphere-quarkus-extension</artifactId>
        <version>4.0.4</version>
    </dependency>

    <dependency>
        <groupId>io.quarkus</groupId>
        <artifactId>quarkus-undertow</artifactId>
    </dependency>

    <dependency>
        <groupId>io.quarkus</groupId>
        <artifactId>quarkus-websockets</artifactId>
    </dependency>

    <dependency>
        <groupId>io.quarkus</groupId>
        <artifactId>quarkus-jackson</artifactId>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>io.quarkus</groupId>
            <artifactId>quarkus-maven-plugin</artifactId>
            <version>${quarkus.version}</version>
            <extensions>true</extensions>
            <executions>
                <execution>
                    <goals><goal>build</goal></goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

## 2. Configure

In `application.properties`:

```properties
quarkus.atmosphere.packages=com.example.chat
```

The extension auto-configures the `AtmosphereServlet` and handles build-time annotation scanning.

### Available Properties

| Property | Default | Description |
|----------|---------|-------------|
| `quarkus.atmosphere.packages` | *(none)* | Packages to scan for annotations |
| `quarkus.atmosphere.servlet-path` | `/atmosphere/*` | Servlet URL mapping |
| `quarkus.atmosphere.session-support` | `false` | Enable HttpSession support |
| `quarkus.atmosphere.heartbeat-interval-in-seconds` | *(default)* | Heartbeat frequency |

## 3. Create the Chat Service

The code is identical to other deployment models — `@ManagedService` works the same everywhere:

```java
@ManagedService(path = "/atmosphere/chat",
    atmosphereConfig = "org.atmosphere.cpr.maxInactiveActivity=120000")
public class Chat {

    @Inject
    private AtmosphereResource r;

    @Inject
    private AtmosphereResourceEvent event;

    @Ready
    public void onReady() {
        // Connection is ready
    }

    @Disconnect
    public void onDisconnect() {
        if (event.isClosedByClient()) {
            // Client closed the connection
        }
    }

    @Message(encoders = {JacksonEncoder.class}, decoders = {JacksonDecoder.class})
    public Message onMessage(Message message) {
        return message;
    }
}
```

You also need a `Message` class and `JacksonEncoder`/`JacksonDecoder` — these are identical to the Spring Boot guide. See [Getting Started with Spring Boot](Getting-Started-with-Spring-Boot#4-create-the-message-class) for the full code.

## 4. Add the Client

Place `atmosphere.js` in `src/main/resources/META-INF/resources/javascript/`. You can grab the latest build from
[atmosphere.js releases](https://github.com/Atmosphere/atmosphere/tree/main/atmosphere.js) or install via npm:

```bash
npm install atmosphere.js@5
cp node_modules/atmosphere.js/dist/atmosphere.js src/main/resources/META-INF/resources/javascript/
```

Create `src/main/resources/META-INF/resources/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Atmosphere 4.0 Chat — Quarkus</title>
    <script src="javascript/atmosphere.js"></script>
    <style>
        body { font-family: sans-serif; max-width: 600px; margin: 40px auto; }
        #messages { height: 300px; overflow-y: auto; border: 1px solid #ccc; padding: 10px; margin-bottom: 10px; }
        #messages p { margin: 4px 0; }
        #input { width: 100%; padding: 8px; font-size: 14px; }
    </style>
</head>
<body>
    <h2>Atmosphere 4.0 Chat — Quarkus</h2>
    <div id="messages"></div>
    <input id="input" placeholder="Enter your name, then start chatting..." disabled />
    <script src="javascript/app.js"></script>
</body>
</html>
```

Create `src/main/resources/META-INF/resources/javascript/app.js`:

```javascript
document.addEventListener('DOMContentLoaded', async () => {
    const messages = document.getElementById('messages');
    const input = document.getElementById('input');
    let author = null;

    function addMessage(text) {
        const p = document.createElement('p');
        p.textContent = text;
        messages.appendChild(p);
        messages.scrollTop = messages.scrollHeight;
    }

    const subscription = await atmosphere.atmosphere.subscribe(
        {
            url: `${location.protocol}//${location.host}/atmosphere/chat`,
            transport: 'websocket',
            fallbackTransport: 'long-polling',
            trackMessageLength: true,
            contentType: 'application/json'
        },
        {
            open: (response) => {
                addMessage(`Connected via ${response.transport}. Enter your name:`);
                input.disabled = false;
                input.focus();
            },
            message: (response) => {
                const body = response.responseBody.trim();
                if (body.length <= 1) return; // heartbeat
                try {
                    const msg = JSON.parse(body);
                    addMessage(`${msg.author}: ${msg.message}`);
                } catch (e) { /* ignore */ }
            },
            close: () => addMessage('Disconnected.'),
            error: () => addMessage('Connection error.')
        }
    );

    input.addEventListener('keydown', (e) => {
        if (e.key !== 'Enter' || !input.value.trim()) return;
        if (!author) author = input.value.trim();
        subscription.push(JSON.stringify({
            author: author,
            message: input.value.trim()
        }));
        input.value = '';
    });
});
```

## 5. Run in Dev Mode

```bash
mvn quarkus:dev
```

Open `http://localhost:8080` and start chatting!

## Native Image

The Quarkus extension supports GraalVM native compilation:

```bash
mvn package -Dnative
./target/atmosphere-quarkus-chat-4.0.4-runner
```

The extension registers all Atmosphere classes for reflection at build time, so native images work out of the box.

## How It Works

The Quarkus extension differs from other deployment models in how it initializes:

1. **Build time** — `AtmosphereProcessor` scans for `@ManagedService`, `@RoomService`, and other Atmosphere annotations, registering classes for reflection
2. **Build time** — JSR-356 WebSocket endpoints are registered via `AtmosphereRecorder`
3. **Runtime** — `QuarkusAtmosphereServlet` initializes the framework with the pre-scanned annotation map
4. **Runtime** — `QuarkusAtmosphereObjectFactory` delegates bean creation to the Arc CDI container

This build-time processing is what makes Quarkus startup fast and native-image compatible.

## Adding Rooms

`@RoomService` works out of the box — the extension scans it at build time alongside `@ManagedService`:

```java
@RoomService(path = "/chat/{roomId}", maxHistory = 50)
public class ChatRoom {

    @Message(encoders = {JacksonEncoder.class}, decoders = {JacksonDecoder.class})
    public Message onMessage(Message message) {
        return message;
    }
}
```

See [Understanding @RoomService](Understanding-RoomService) for the full annotation reference.

## AI / LLM Streaming

The Atmosphere AI module adds real-time LLM token streaming over WebSocket. Add the dependency:

```xml
<dependency>
    <groupId>org.atmosphere</groupId>
    <artifactId>atmosphere-ai</artifactId>
    <version>4.0.4</version>
</dependency>
```

Configure via environment variables:

```bash
export LLM_MODE=remote            # or "local" for Ollama
export LLM_MODEL=gemini-2.5-flash # or gpt-4o, llama3.2, etc.
export LLM_API_KEY=your-key
```

See [AI / LLM Streaming](AI-LLM-Streaming) for the full guide, including adapter integration and virtual room members.
