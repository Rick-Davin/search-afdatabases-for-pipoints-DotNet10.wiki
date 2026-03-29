## AssetServer (required string)

This would be the name of your PISystem aka Asset Server aka AF Server.  We do not specify PIServer(s) since we will grab that from the AFAttributes.  However, your PIServer's Known Server Table must now be file based and would like reside in C:\ProgramData\OSIsoft\AF\PIDataArchiveKST.config.

## DatabaseSearchPattern (required string)

This could contain the name of the AFDatabase on the above AssetServer, but it could be a pattern, meaning the wildcards "*" or "?" are allowed.  If you have a few, moderately small databases, the naming pattern could be okay.  But it you have big databases, it is recommended to reference them individually by name due to:

1. The length of processing time involved, and
1. You run the risk of exceeding 1 million rows in Excel.

## OutputFolderPath (required string, default "Output")

This path is relative to the directory containing the application's EXE.  If you put in a simple name such as "Output", then it will create sub-directory named "Output" under the EXE's directory.  However, this feature contains "Path" in its name so you can put in a fully qualified drive and folder path if you desire.



