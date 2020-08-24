###  **TranslationEngine() is the function that transcribe and translate the audio.**

## Arguments
The TranslationEngine() function need 4 arguments in the following order: </br> 
- "AudioFilePath"
- "SourceLanguageCode-SourceCountryCode"
- "SourceLanguageCode"
- "DestinationLanguageCode"

</br>_Exemple (a French audio that we want to translate into Japanese):_
```python
TranslationEngine("audio.wav", "fr-FR", "fr", "ja")
```
</br>[Language Code List](https://cloud.google.com/translate/docs/languages "Language Code List")</br>

## How to get the translated text
**The Translated text can be get with a basic print.**
```python
print(TranslationEngine("audio.wav", "fr-FR", "fr", "ja")) 
```

</br>