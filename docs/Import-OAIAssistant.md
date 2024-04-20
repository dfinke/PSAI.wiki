---
external help file: PSAI-help.xml
Module Name: psai
online version: https://platform.openai.com/docs/api-reference/threads/getThread
schema: 2.0.0
---

# Import-OAIAssistant

## SYNOPSIS
Imports an OAI Assistant from a JSON file.

## SYNTAX

```
Import-OAIAssistant [-Path] <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Import-OAIAssistant function imports an OAI Assistant from a JSON file and creates a new OAI Assistant object.

## EXAMPLES

### EXAMPLE 1
```
Import-OAIAssistant -Path "C:\OAIAssistant.json"
```

This example imports an OAI Assistant from the "C:\OAIAssistant.json" file.

## PARAMETERS

### -Path
The path to the JSON file containing the OAI Assistant properties.

```yaml
Type: String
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
