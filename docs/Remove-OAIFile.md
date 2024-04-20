---
external help file: PSAI-help.xml
Module Name: psai
online version: https://platform.openai.com/docs/api-reference/files/delete
schema: 2.0.0
---

# Remove-OAIFile

## SYNOPSIS
Removes a file from the OpenAPI server.

## SYNTAX

```
Remove-OAIFile [[-id] <Object>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Remove-OAIFile function removes a file from the OpenAPI server using the specified file ID.

## EXAMPLES

### EXAMPLE 1
```
Remove-OAIFile -id "12345"
```

This example removes the file with the ID "12345" from the OpenAPI server.

## PARAMETERS

### -id
The ID of the file to be removed.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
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

[https://platform.openai.com/docs/api-reference/files/delete](https://platform.openai.com/docs/api-reference/files/delete)

