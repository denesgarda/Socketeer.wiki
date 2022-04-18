# Examples

## Chat App

We will be making a demo Java chat app to show how Socketeer works. 

Let's create two Java projects: one called ``ChatAppServer`` and one called ``ChatAppClient``.

### Making the Server

Let's create an empty main class for now.

```java
public class Main {
    public static void main(String[] args) {
        
    }
}
```

Let's create a basic GUI window. It'll have a ``JPanel``, a ``JScrollPane`` with a ``JTextArea`` in it, and a ``JTextField``. I'll skip the GUI creation process because this is a demonstration for Socketeer.

```java
public class Window extends JFrame {
    private JPanel panel;
    private JTextArea textArea;
    private JTextField textField;
    private JScrollPane scrollPane;

    public Window() {
        super("Chat App Server");
        this.setSize(600, 600);
        this.setResizable(false);
        this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        this.setLocationRelativeTo(null);
        textArea.setEditable(false);
        this.setContentPane(panel);
        this.setVisible(true);
    }
}
```

Let's create a ``processInput`` method in ``Main`` where we'll handle the requests by the server administrator.

```java
public static boolean processInput(String input) {
    return true;
}
```

Let's add a key listener to the ``textField`` in ``Window``.

```java
textField.addKeyListener(new KeyAdapter() {
    @Override
    public void keyPressed(KeyEvent e) {
        if (e.getKeyCode() == KeyEvent.VK_ENTER) {
            boolean b = Main.processInput(textField.getText());
            if (b) {
                textField.setText("");
            } else {
                System.out.println("Invalid input");
            }
        }
    }
});
```

Let's create a ``Server`` class, too.

```java
public class Server extends SocketeerServer {
    protected Server() throws UnknownHostException {
        this.listen(12000);
    }

    @Override
    public void onEvent(Event event) {
        
    }
}
```

We can initialize the classes we just made in ``Main``.

```java
public class Main {
    public static Window window;
    public static Server server;
    
    public static void main(String[] args) throws UnknownHostException {
        window = new Window();
        server = new Server();
    }

    public static boolean processInput(String input) {
        return true;
    }
}
```

We can create a ``TextAreaOutputStream`` class to output things to the GUI console.

```java
public class TextAreaOutputStream extends OutputStream {
    private final JTextArea textArea;
    private final StringBuilder sb = new StringBuilder();
    private String title;

    public TextAreaOutputStream(final JTextArea textArea, String title) {
        this.textArea = textArea;
        this.title = title;
        sb.append(title);
    }

    @Override
    public void flush() {
    }

    @Override
    public void close() {
    }

    @Override
    public void write(int b) throws IOException {

        if (b == '\r')
            return;

        if (b == '\n') {
            final String text = sb.toString() + "\n";
            SwingUtilities.invokeLater(new Runnable() {
                public void run() {
                    textArea.append(text);
                }
            });
            sb.setLength(0);
            sb.append(title);
            return;
        }

        sb.append((char) b);
    }
}
```

We can add the following line into the ``Window`` constructor.

```java
System.setOut(new PrintStream(new TextAreaOutputStream(textArea, "")));
```

Let's keep all the nicknames and clients in a ``LinkedList`` in ``Server``.

```java
public static LinkedList<String> nicknames = new LinkedList<>();
public static LinkedList<Connection> clients = new LinkedList<>();
```

We can handle all the following events in our ``Server`` class.

```java
@Override
public void onEvent(Event event) {
    try {
        if (event instanceof ClientConnectEvent) {
            ((ClientConnectEvent) event).getConnection().nextIn(new Queueable() {
                @Override
                public void nextIn(String s) throws IOException {
                    if (nicknames.contains(s)) {
                        ((ClientConnectEvent) event).getConnection().send("Nickname is taken");
                    } else {
                        nicknames.add(s);
                        clients.add(((ClientConnectEvent) event).getConnection());
                        for (Connection connection : clients) {
                            connection.send(s + " joined");
                        }
                        System.out.println(s + " joined");
                    }
                }
            });
        }
        if (event instanceof ClientDisconnectEvent) {
            for (Connection connection : clients) {
                connection.send(nicknames.get(clients.indexOf(((ClientDisconnectEvent) event).getConnection())) + " left");
            }
            System.out.println(nicknames.get(clients.indexOf(((ClientDisconnectEvent) event).getConnection())) + " left");
            nicknames.remove(clients.indexOf(((ClientDisconnectEvent) event).getConnection()));
            clients.remove(((ClientDisconnectEvent) event).getConnection());
        }
        if (event instanceof ReceiveEvent) {
            for (Connection connection : clients) {
                connection.send("[" + nicknames.get(clients.indexOf(((ReceiveEvent) event).getConnection())) + "]: " + ((ReceiveEvent) event).getData());
            }
            System.out.println("[" + nicknames.get(clients.indexOf(((ReceiveEvent) event).getConnection())) + "]: " + ((ReceiveEvent) event).getData());
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

Next, we can make the ``processInput`` method.

```java
public static boolean processInput(String input) {
    try {
        for (Connection connection : Server.clients) {
            connection.send("[Server]: " + input);
        }
        System.out.println(input);
    } catch (Exception e) {
        e.printStackTrace();
    }
    return true;
}
```

### Making the Client

For our client, let's make an empty main class.

```java
public class Main {
    public static void main(String[] args) {
        
    }
}
```

Let's copy over the ``TextAreaOutputStream`` class to the client, and make a ``Window`` class the same way.

Then, we can create the ``Client`` class.

```java
public class Client extends SocketeerClient {
    public static Connection connection;
    
    protected Client(String address, String nickname) throws IOException {
        connection = this.connect(address, 12000);
        connection.send(nickname);
    }

    @Override
    public void onEvent(Event event) {
        if (event instanceof ReceiveEvent) {
            System.out.println(((ReceiveEvent) event).getData());
        }
    }
}
```

Let's add the following vairables to our ``Main`` class.

```java
public static Window window;
public static Client client;
```

Then, we can add the following to our main method.

```java
String address = JOptionPane.showInputDialog("Enter Server Address");
String nickname = JOptionPane.showInputDialog("Enter Nickname");
window = new Window();
client = new Client(address, nickname);
```

We can then add the following to our ``processInput`` method.

```java
public static boolean processInput(String input) {
    try {
        Client.connection.send(input);
    } catch (Exception e) {
        e.printStackTrace();
    }
    return true;
}
```

The chat app should now be fully complete!