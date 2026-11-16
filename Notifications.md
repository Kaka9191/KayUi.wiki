Notifications

KayUI includes a built-in notification system.

Basic Usage

KayUI:Notify(
    "KayUI",
    "Library loaded successfully!",
    3
)

Parameters

Parameter| Description
Title| Notification title
Message| Notification message
Duration| Display duration in seconds

Example

MainTab:AddButton({
    Name = "Show Notification",

    Callback = function()
        KayUI:Notify(
            "My Hub",
            "Hello from KayUI!",
            5
        )
    end
})

"Back to Home" (Home)