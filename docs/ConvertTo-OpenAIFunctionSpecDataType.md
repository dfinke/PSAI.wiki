---
external help file: PSAI-help.xml
Module Name: psai
online version: https://platform.openai.com/docs/assistants/tools/defining-functions
schema: 2.0.0
---

# ConvertTo-OpenAIFunctionSpecDataType

## SYNOPSIS
Converts a .NET data type to an OpenAI Function Spec data type.

## SYNTAX

```
ConvertTo-OpenAIFunctionSpecDataType [[-targetType] <Object>] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
This function takes a .NET data type as input and returns the corresponding OpenAI Function Spec data type.

## EXAMPLES

### EXAMPLE 1
```
ConvertTo-OpenAIFunctionSpecDataType -targetType 'int32'
Returns 'number'.
```

### EXAMPLE 2
```
ConvertTo-OpenAIFunctionSpecDataType -targetType 'switchparameter'
Returns 'boolean'.
```

## PARAMETERS

### -targetType
The .NET data type to convert.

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
