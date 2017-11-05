Message CODES, are Bottles **Alerts**, made available by the user.
You can use these **CODES** to request support or more simply to track events.

**CODE Priority:**
- HIGH (Important messages, note it)
- NORMAL (Routine Messages)
- IGNORE

**CODES:**
- **NO_BOTTLES_DIR** Priority: NORMAL  
 The .Bottles directory was not found on the system. Normally this message is displayed at the first startup or after deleting the directory.
- **BOTTLE_NAME_ERROR** Priority: HIGH  
 Bottle name contains characters that are not allowed (special characters).
- **BOTTLE_ALREADY_EXISTS** Priority: HIGH  
 A Bottle with the same name already exists. As a result, the Bottle is displayed.
- **NO_VERSION_FILE** Priority: HIGH  
 The version.bottle file was not found. This Bottle will be treated as a 32 Bit, could result in errors.
- **POL_WITHOUT_CONFIG** Priority: IGNORE  
 The configuration file for the POL wineprefix was not found. As a result, it is ignored.
- **POL_TO_BOTTLE_DISCLAIMER** Priority: HIGH  
 TThis is displayed during the conversion process of a POL wineprefix in Bottle.  
 Note that Bottles uses the Wine version installed on the system.  
 After the conversion, the programs installed in the bottle may not work properly.The original version of the POL wineprefix will remain intact.