1. Download Godot v3.4.1-rc binary
* LINK: https://github.com/godot-extended-libraries/lottie/actions/runs/1446382768

2. Download Windows export template
* LINK: https://github.com/mattdamon108/lottie/actions/runs/1449428354

3. Put the windows export templates into `~/Library/Application Support/Godot/templates/3.4.1-rc` after renaming the files respectively.
* godot.windows.opt.64.exe -> windows_64_release.exe
* godot.windows.opt.debug.64.exe -> windows_64_debug.exe

4. Download Javascript export template
* LINK: https://github.com/mattdamon108/lottie/actions/runs/1448870166

5. Unzip both files and get the zip files from it, rename files and put both files into `~/Library/Application Support/Godot/templates/3.4.1-rc`
* godot.javascript.opt.zip -> webassembly_release.zip
* godot.javascript.opt.debug.zip -> webassembly_debug.zip

> You need to launch the HTML5 preview server in Godot editor before exporting the project into web.