## AssetServer (required string)

This would be the name of your PISystem aka Asset Server aka AF Server.  We do not specify PIServer(s) since we will grab that from the AFAttributes.  However, your PIServer's Known Server Table must now be file based and would like reside in C:\ProgramData\OSIsoft\AF\PIDataArchiveKST.config.

## DatabaseSearchPattern (required string)

This could contain the name of the AFDatabase on the above AssetServer, but it could be a pattern, meaning the wildcards "*" or "?" are allowed.  If you have a few, moderately small databases, the naming pattern could be okay.  But it you have big databases, it is recommended to reference them individually by name due to:

1. The length of processing time involved, and
1. You run the risk of exceeding 1 million rows in Excel.

## OutputFolderPath (required string, default "Output")

This path is relative to the directory containing the application's EXE.  If you put in a simple name such as "Output", then it will create sub-directory named "Output" under the EXE's directory.  But this feature contains "Path" in its name so you can put in a fully qualified drive and folder path if you desire.

## AFSearchPageSize (int, default 1000)

This is the same default as AF, and should be sufficient for most cases.  However, just because I think it should be good enough does not mean I should prevent others from their own setting.

## ShowRelativePIPoints (Boolean, default False)

AFAttributes using the PIPoint data reference can directly refer to a PIPoint on a PIServer, or can indirectly refer to another AFAttribute that itself refers to a PIPoint on a PIServer.  Such an indirect reference is considered relative to the attribute being configured.  If you want to only find all directly referenced PIPoints, use **False**.

## ShowCurrentValue (Boolean, default False)

PI Data calls can be expensive, though the CurrentValue (formerly snapshot) should be fairly fast.  This feature is a configurable option, but I personally would use True.

## ShowFirstRecorded (Boolean, default False)

WARNING: This can be a sluggish call.

## OutputWriter (nullable string, default null)

I would like to say there are 2 acceptable values: "Excel" and "Text".  But the way the code is written, a case-insensitive check is made to see if the value is "Excel", in which case the ExcelWriter is used.  If the check fails, then TextWriter is used.

## UseReportAutoSave (Boolean, default True)

I would like to think this app is superfast and would complete in less than 1-minute.  But for large, complicated systems and if the PI data calls are requested, then it could run for awhile.  A setting of True here would allow for the app to intermittently save the output results.  A setting of False means the app will completely run before it attempts to save the output to file.

## AutoSaveSeconds (int, default -1)

If **UseReportAutoSave **is False, this setting is ignored.  Any value less than or equal to 0 will use the DefaultAutoSave seconds of 120 (or 2-minutes).

## TagGroupingSeparators (nullable List<string>, default null)

This is an optional, non-standard feature related to tag naming.  I worked in a shop where for years we used the foward-slash, "/", to separate customer names in the preface of the tag name.  E.g. "Customer1/tagX", "Customer2/tagY", "Customer3/tagZ", etc.  The grouping would therefore be "Customer1", "Customer2", "Customer3", or null.

Why not call it TagGroupingSeparator singular?  Because staffing changes, products change, and naming standards change.  I wanted to allow for the possibility that over time there could be more than just one separator character.

