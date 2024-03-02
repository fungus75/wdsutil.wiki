Tabfilter only supports import, no export.

As the name says, it deals with tab-delimited metafiles and also implements filtering functionality.

Example filter-config:
```
{
	"tabfile":"H:\\tmp\\STT4SG-350\\test.tsv",
	"hasHeader":true,
	"encoding":"utf-8",
	"header":[],
	"basepathwave":"H:\\tmp\\STT4SG-350\\clips__test",
	"audioformat":"mp3",
	"wave_convert_command":"ffmpeg -i {origfilename} {wavefilename}",
	"fields":{
		"audiofile":"path",
		"text":"sentence",
		"region":"canton",
		"age":"age",
		"sex":"gender"
	},
	"adjustaudiofilename":"replaceExtension",
	"conversion":{
		"sex":{
			"male":"m",
			"female":"f"
		}, "age":{
			"teens":"<20",
			"twenties":"20+",
			"thirties":"30+",
			"fourties":"40+",
			"fifties":"50+",
			"sixties":"60+"
		}
	},
	"filter":{
		"and":{
			"canton":"SG",
			"gender":"male",
			"age":"twenties"
		}
	},
	"includeprotocol":"c:\\temp\\included.tsv"
}
```

Description of the fields:
* tabfile: full path of the index-file (tabulator-index file for the dataset)
* hasHeader: true, if first line is header, otherwise false. If false, you have to supply the field header
* header: array of string: field-names in same order as in tabfile
* encoding: charset of tabfile
* basepathwave: the base-path combined with the audiofile-field must be the full path of the audio-file
* audioformat: audio-format (extension) used by corpus. All other formats that wav will be converted
* wave_convert_command: command to be used to convert audio-format to wav. Use {origfilename} and {wavefilename} as placeholder
* adjustaudiofilename: method, how the filename given in audiofile-field has to be converted to get correct audio-file
* fields: match the required fields to the fieldnames of tabfile, in that case:
  * audiofile: the name of the audiofile is in the field called "path" in tabfile
  * text: the text itself is in the field called "sentence" in tabfile
* conversion: explains how different fields (currently only sex and age could be converted)
* filter: defines and/or filters that must be matched to be included in dataset:
  * and: each of the filters must be mach to be included
  * or: at least one filster must macht to be included
  * if both and and or are given, all and must match and one of the or must match to be included.
* includeprotocol: Protocolfile: for each included line, the full textline from tabfile will be copied

Note: 
* Converted Wave-Files will stay in folder. That is used to speed up following executions: each non-wave-file will only be converted once.
* if or-filter is given, but array consist of no entry: no line will be included into dataset, because not even one of the or-filter matched.


