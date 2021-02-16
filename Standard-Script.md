## Standard Script

### Preparing the script
1. Begin by downloading the latest release of this code.  Extract the folder "VirusTotalIntegration.nuixscript" and its contents from the downloaded zip file into your Nuix scripts directory. In Windows the script directory is likely going to be either of the following:
```
    %appdata%\Nuix\Scripts - User level script directory
    %programdata%\Nuix\Scripts - System level script directory
```


2. Get an API key from VirusTotal (See [Requesting a new API key](https://github.com/Nuix/VirusTotal-Integration/wiki/VirusTotal-API-Key#requesting-a-new-api-key))
3. Open [VirusTotalIntegration.py](https://github.com/Nuix/VirusTotal-Integration/blob/master/Python/VirusTotalIntegration.nuixscript/VirusTotalIntegration.py) in a text editor, scroll down to the APIKEY row, and insert your API key between the double quotes.

![image](https://user-images.githubusercontent.com/3867456/108061575-6cccfc80-7050-11eb-945f-b5b6c26dc322.png)

4. You may wish to optionally modify other settings at this stage (see optional changes below).

4. Save the script and close the text editor.

#### Optional changes
You can also adjust some of the values that are added to the item, and the sleep time between each API request (for rate limiting). These changes are detailed below:

| Property Name | Default Value            | Description |
| ------------- | ------------------------ | ----------- |
| SLEEP_TIME    | 15            | Numerical value. Indicates the number of seconds the script will wait between sending queries to the API. This can be set to 0 if using a premium API key, as the sleep just helps with rate limiting with the public API |  
| SET_VHASH | True | Should vHash value be extracted? Set to False to NOT include it as a property |
| SET_IMPHASH | True | Should import hash value be extracted? Set to False to NOT include it as a property |
| SET_AUTHENTIHASH | True | Should Autentichash value be extracted? Set to False to NOT include it as a property |
| SET_YARA | True | Should Yara community matches be included in results? Set to False to NOT include it as a property |
| SET_TAGS | True | Should tags be set based on VirusTotal tags? Set to False to NOT tag items |


### Running the script
1. With your case open, select one or more items that you want to check against VirusTotal.
2. Run the script by opening the "Scripts" menu and selecting "Virus Total Integration".
3. A box will appear to indicate your progress. _Note_ if you cancel this it will not remove custom-metadata from items that have already been checked against virus total.
4. When the script completes, a custom metadata field is available under the Metadata tab in the Preview pane. The custom data shows the VirusTotal hits under the Value column, as well as an optional properties like vHash that you included.

![image](https://user-images.githubusercontent.com/3867456/108062927-650e5780-7052-11eb-83ae-5ce72318794b.png)


