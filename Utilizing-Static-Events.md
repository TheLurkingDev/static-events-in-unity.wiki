* Create the static event

```c#
public static event Action<MouseButton> OnAnyMouseClick = delegate { };
public static event Action<KeyCode> OnAnyKeyPressed = delegate { };
```

* Utilizing the events
```c#
public class ClickableSprite : MonoBehaviour
    {
        public static event Action<ClickableSprite> OnAnySpriteClicked = delegate { };

        private BoxCollider2D _collider;
        private Camera _mainCamera;

        public void HandleMouseClick(MouseButton mouseButton)
        {
            Debug.Log("You clicked: " + mouseButton.ToString());
        }

        private void Awake()
        {
            _collider = GetComponent<BoxCollider2D>();
            _mainCamera = Camera.main;
            InputHandler.OnAnyMouseClick += HandleMouseClick;
        }
    }
```