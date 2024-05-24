Due to the fact that signing Mac apps requires the Apple Developer Program, which is available for an additional fee.  
So I can't afford to sign apps at the moment.  

So you may open the app with _**"ntust-auto-repeal-votes" is damaged and can't be opened. You should move it to the Trash. You should move it to the Trash.**_  

<img width="372" alt="Screenshot 2024-05-24 at 4 11 31 PM" src="https://github.com/CRT-HAO/ntust-auto-repeal-votes/assets/31580253/478a5a94-15c2-481d-9541-532b4f65beda">

## Solution
In order to bypass the signature verification, you will need to remove the attributes attached to the app by macOS using the following command.  
```bash
xattr -cr /Applications/ntust-auto-repeal-votes.app
```