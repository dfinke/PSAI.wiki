---
external help file: PSAI-help.xml
Module Name: psai
online version: https://platform.openai.com/docs/api-reference/files/list
schema: 2.0.0
---

# Get-OAIFile

## SYNOPSIS
Retrieves files from a specified URL.

## SYNTAX

```
Get-OAIFile [[-purpose] <Object>] [-Raw] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-OAIFile function retrieves files from a specified URL using the specified HTTP method.
It supports filtering files based on the purpose parameter.

## EXAMPLES

### EXAMPLE 1
```
Get-OAIFile -purpose fine-tune
Retrieves files from the specified URL with the purpose set to 'fine-tune'.
```

## PARAMETERS

### -purpose
Specifies the purpose of the files to retrieve.
Valid values are 'fine-tune', 'fine-tune-results', and 'assistants'.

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

### -Raw
{{ Fill Raw Description }}

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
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

[https://platform.openai.com/docs/api-reference/files/list](https://platform.openai.com/docs/api-reference/files/list)

