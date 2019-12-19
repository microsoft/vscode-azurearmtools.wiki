## VERSION_ID: unbound variable
This is a known issue for the dotnet install scripts on Arch Linux, see https://github.com/dotnet/vscode-dotnetcore/issues/11.  You may be able to work around it by using `export VERSION_ID=0` at the terminal, then re-running the install command by hand (see the output window for Azure Resource Manager Tools).
