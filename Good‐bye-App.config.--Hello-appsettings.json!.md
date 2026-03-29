As this app uses the newly released **AFSDK for .NET **NuGet package, I will assume the reader is coming from AFSDK from .NET Framework, where the **App.Config** is where you held properties or settings for your app.  These settings were in a flat-space but also many were statically-typed.

With **AFSDK for .NET 8** and beyond, the App.config is replaced with an **appsettings.json** or perhaps an **appsettings._DEVELOPMENT_.json**.  This supports 3 data types: Boolean, Double for numeric, and everything else is a String.  The good news is that json allows structured input if you so desire.

## Features

On issue I have is getting hung-up on terminology.  There is a preponderance of terms like "settings", "properties", or "configuration".  This has the potential to muddy the conversation.  I was watching a YouTube by NDC Conferences when I saw them use "features".  That was a synonym I could embrace without as it offered some clarity.

So what I previously called properties or settings in App.config, I now call "Features" in appsettings.json.  At present, everything in my appsettings.json belongs to Features; nonetheless, I still have a dedicated Section named "Features" since many other NuGet packages may also write their own settings to appsetttings.json.  For instance, some loggers will put their configuration info inside of appsettings.json.  By relying upon my own section named "Features", I keep this cleanly walled-off from other packages.