---
external help file: PSAI-help.xml
Module Name: psai
online version: https://platform.openai.com/docs/assistants/tools/defining-functions
schema: 2.0.0
---

# ConvertTo-OAIAssistant

## SYNOPSIS
Converts the Assistant configuration to an OAIAssistant object.

## SYNTAX

```
ConvertTo-OAIAssistant [[-AssistantConfig] <Object>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The ConvertTo-OAIAssistant function takes an Assistant configuration as input and converts it to an OAIAssistant object.
The Assistant configuration can be provided as a JSON file path or as a JSON string.

## EXAMPLES

### EXAMPLE 1
```
ConvertTo-OAIAssistant -AssistantConfig "C:\AssistantConfig.json"
```

This example converts the Assistant configuration stored in the "C:\AssistantConfig.json" file to an OAIAssistant object.

### EXAMPLE 2
```
ConvertTo-OAIAssistant -AssistantConfig '{"name": "MyAssistant"}'
```

This example converts the Assistant configuration provided as a JSON string to an OAIAssistant object.

## PARAMETERS

### -AssistantConfig
The Assistant configuration.
It can be provided as a file path to a JSON file or as a JSON string.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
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
