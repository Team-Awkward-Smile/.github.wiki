Even though Godot natively supports external text editors, setting them up is quite a pain. Following the steps below should help you resolve any possible issues that may arise.

In VS Code, go to the Extensions tab and search for "Godot". Download both the `C# Tools For Godot` as well as `godot-tools`

![image](https://github.com/Team-Awkward-Smile/.github/assets/49737868/d19d901c-36c8-40ac-851e-8868a9583e89)

After installing them, click the gear icon next to C# Tools For Godot to open it's settings Page

## C# Tools For Godot
Configuring this extension is easy. Just paste the path to the Godot's executable on the `Executable Path` box

![image](https://github.com/Team-Awkward-Smile/.github/assets/49737868/4399268b-f72a-4341-b6d6-83b24c2d6373)

## godot-tools
Now this is where problems may occur. First of all, paste the path to the .exe on the first box, just you did previously

![image](https://github.com/Team-Awkward-Smile/.github/assets/49737868/183c9103-c209-4079-9f00-6d2a5fde5ae4)

All the other options can be set up to your preference (or left at their default values), but 2 of them require special attention: `Gdscript_lsp_server_host` and `Gdscript_lsp_server_port`. Even when not working with GDScript, connecting to Godot's Language Server is required for features like auto-complete, documentation, and error checking.

In Godot, go to `Editor > Editor Settings > Network > Language Server` and note the two values set for `Remote Host` and `Remote Port`. Those values MUST be the same as the ones in VS Code for the connection to work

![image](https://github.com/Team-Awkward-Smile/.github/assets/49737868/beefbc81-8f19-4167-91a3-0dfd94d2882d)
![image](https://github.com/Team-Awkward-Smile/.github/assets/49737868/0736dcc2-1a57-4ba8-a6f5-1be9217f161e)

You must use a free port for the Remote Port value. Explaining how to select a free port from your network is beyond the scope of this tutorial, so any questions can be posted in the Discord server.

After setting up Godot and both extensions, double clicking a script should automatically open VS Code, and it should successfully connect to Godot. A little `Connected` button will appear at the bottom of the screen if everything goes right.

![image](https://github.com/Team-Awkward-Smile/.github/assets/49737868/c4724d4d-ac18-41d5-8c10-6c07609c13b0)
