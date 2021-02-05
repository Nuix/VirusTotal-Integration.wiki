## Standard Script

### Preparing the script
1. Begin by downloading the latest release of this code.  Extract the folder "VirusTotalIntegration.nuixscript" and its contents from the downloaded zip file into your Nuix scripts directory. In Windows the script directory is likely going to be either of the following:
```
    %appdata%\Nuix\Scripts - User level script directory
    %programdata%\Nuix\Scripts - System level script directory
```


2. Get an API key from VirusTotal (See [Requesting a new API key](https://github.com/Nuix/VirusTotal-Integration/wiki/VirusTotal-API-Key#requesting-a-new-api-key))
3. Open [VirusTotalIntegration.py](https://github.com/Nuix/VirusTotal-Integration/blob/master/Python/VirusTotalIntegration.nuixscript/VirusTotalIntegration.py) in a text editor, scroll down to the apikey row, and insert your API key between the double quotes.

![image](https://user-images.githubusercontent.com/11775738/53526965-7d1df280-3a9a-11e9-8dac-6d294278afdf.png)

4. Save the script and close the text editor.

### Running the script
1. With your case open, select one or more items that you want to check against VirusTotal.
2. Run the script by opening the "Scripts" menu and selecting "Virus Total Integration"
3. When the script completes, a custom metadata field is available under the Metadata tab in the Preview pane. The custom data shows the VirusTotal hits under the Value column.

![image](https://user-images.githubusercontent.com/11775738/53527001-9626a380-3a9a-11e9-918c-cc70589d1b6a.png)
