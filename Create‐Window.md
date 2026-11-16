Creating a Window

The "CreateWindow()" function creates the main KayUI interface.

Basic Usage

local Window = KayUI:CreateWindow({
    Name = "My Interface",
    Theme = "Blue",
    Width = 540,
    Height = 370
})

Parameters

Parameter| Description
Name| Window title
Theme| Visual theme
Width| Window width
Height| Window height

Example

local Window = KayUI:CreateWindow({
    Name = "My Hub",
    Theme = "Purple",
    Width = 540,
    Height = 370
})

Available Themes

- Blue
- Purple
- Red

See "Themes" (Themes) for more information.

Next Step

"Creating Tabs" (Tabs)

"Back to Home" (Home)