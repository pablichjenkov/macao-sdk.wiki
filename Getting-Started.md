## Getting started!

The best way to get started is by creating a **HelloWorld** type of app, are you ready?

A simple node will look something like this:

```kotlin
class HelloWorldNode : Node() {

    private val helloWorldState = HelloWorldState()

    @Composable
    override fun Content(modifier: Modifier) {
        // We want to handle back press events in this Node so we add a BackPressHandler
        BackPressHandler { backPressedCallbackHandler.onBackPressed() }
        HelloWorldView(helloWorldState)
    }

}

@Composable
private fun HelloWorldView(helloWorldState: HelloWorldState) {

    val userName = helloWorldState.userName

    Column(
        modifier = Modifier.fillMaxSize(),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text("Enter your name:")
        OutlinedTextField(
            value = userName,
            onValueChange = {
                helloWorldState.userName = it
            }
        )
        Text("Great to meet you: $userName")
    }
}

private class HelloWorldState {
    var userName by mutableStateOf("")
}

```

When you run above code you will get the following screen outputs:
<BR>
<BR>

<img title="Android" src="https://user-images.githubusercontent.com/5303301/212223898-3a36b2e8-d7f0-4e19-9a18-bf653fe6e0e1.png" alt="uistate3-hello-world-android" width="300">



<img title="JVM" width="500" alt="uistate3-hello-world-jvm" src="https://user-images.githubusercontent.com/5303301/212225570-9e90a056-502d-4fc1-90fc-79260faa7775.png">


<img title="Browser" width="800" alt="uistate3-hello-world-web" src="https://user-images.githubusercontent.com/5303301/212225160-2339549f-f136-426e-8280-2c5c73d8aff7.png">

***
Woola!
<BR>
You have created an application that runs in all the platforms. The code in each platform is pretty much the same and looks like bellow:

```kotlin

// Android
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            CompositionLocalProvider(
                LocalBackPressedDispatcher provides AndroidBackPressDispatcher(this@MainActivity),
            ) {
                ComposeApp(
                    onExit = { finish() }
                )
            }
        }
    }
}

// JVM
fun main() =
    singleWindowApplication(
        title = "Hello World",
        state = WindowState(size = DpSize(500.dp, 800.dp))
    ) {
        val jvmBackPressDispatcher = remember {
            DefaultBackPressDispatcher()
        }

        CompositionLocalProvider(
            LocalBackPressedDispatcher provides jvmBackPressDispatcher,
        ) {
            Box(modifier = Modifier.fillMaxSize()) {
                ComposeApp(
                    onExit = {
                        exitProcess(0)
                    }
                )
                FloatingButton(
                    modifier = Modifier.offset(y = 48.dp),
                    alignment = Alignment.TopStart,
                    onClick = { jvmBackPressDispatcher.dispatchBackPressed() }
                )
            }
        }
    }

// Browser
fun main() {
    onWasmReady {
        Window("Hello World") {
            val webBackPressDispatcher = remember {
                DefaultBackPressDispatcher()
            }

            CompositionLocalProvider(
                LocalBackPressedDispatcher provides webBackPressDispatcher,
            ) {
                Box(modifier = Modifier.fillMaxSize()) {
                    ComposeApp(
                        onExit = {
                            // Should hide back button
                        }
                    )
                    FloatingButton(
                        modifier = Modifier.offset(y = 48.dp),
                        alignment = Alignment.TopStart,
                        onClick = { webBackPressDispatcher.dispatchBackPressed() }
                    )
                }
            }
        }
    }
}

```

In the code above, in the JVM and the Browser platforms, I added a `FloatingButton{}` composable to artificially mock a back button type of navigation. This platforms do not have a hardware back button built in and I wanted one, but is up to you, a back button is not needed in these platforms anyways.

As you can see, the code is pretty much the same in all the platforms and the good thing is, it barely change per app. The only code that will vary per app, is the **ComposeAppState** class.

```kotlin
class ComposeAppState {

    private val HelloWorldNode: Node = HelloWorldNode()
    private var onBackPressEventLastCopy: () -> Unit = {}

    init {
        HelloWorldNode.context.rootNodeBackPressedDelegate = ForwardBackPressCallback {
            onBackPressEventLastCopy()
        }
    }

    fun start() {
        HelloWorldNode.start()
    }

    fun stop() {}

    @Composable
    fun PresentContent(
        onBackPressEvent: () -> Unit = {}
    ) {
        onBackPressEventLastUpdate = onBackPressEvent
        HelloWorldNode.Content(Modifier)
    }

}
```

 In this class body you will decide what node type to create as a root of all nodes and how to build your tree and interact with the different platforms apis.
Now that you know how to create a uistate3 App you will go to a more complex case, **ContainerNode**s
