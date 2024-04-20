---
external help file: PSAI-help.xml
Module Name: psai
online version: https://platform.openai.com/docs/assistants/tools/defining-functions
schema: 2.0.0
---

# ConvertFrom-OAIAssistant

## SYNOPSIS
Converts an AI assistant object to Json.

## SYNTAX

```
ConvertFrom-OAIAssistant [-Assistant] <Object> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The ConvertFrom-OAIAssistant function takes an AI assistant object as input and converts it to Json.
It removes certain properties from the object.
This allows you to save and resotre the assisant correctly

## EXAMPLES

### EXAMPLE 1
```
$assistant = New-OAIAssistant 
ConvertFrom-OAIAssistant -Assistant $assistant
```

## PARAMETERS

### -Assistant
The AI assistant object to be converted.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ProgressAction
{{ Fill ProgressAction Description }}

```yaml
Type: ActionPreference
Parameter Sets: (All)
Aliases: proga

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS
