## Getting started!

The best way to get started is by creating a hello world app, are you ready?

A simple node will look something like this:

```kotlin
class HelloWorldNode : Node() {

    private val helloWorldState = HelloWorldState()

    @Composable
    override fun Content(modifier: Modifier) {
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

when you run above code you will get:

<img title="Android" src="https://user-images.githubusercontent.com/5303301/212223898-3a36b2e8-d7f0-4e19-9a18-bf653fe6e0e1.png" alt="uistate3-hello-world-android" width="300">



<img title="JVM" width="500" alt="uistate3-hello-world-jvm" src="https://user-images.githubusercontent.com/5303301/212225570-9e90a056-502d-4fc1-90fc-79260faa7775.png">


<img title="Browser" width="800" alt="uistate3-hello-world-web" src="https://user-images.githubusercontent.com/5303301/212225160-2339549f-f136-426e-8280-2c5c73d8aff7.png">

***
Woola! You have created an application that runs in all the platforms. The code in each platform is pretty much the same and looks like bellow:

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

