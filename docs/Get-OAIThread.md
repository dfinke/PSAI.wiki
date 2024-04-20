---
external help file: PSAI-help.xml
Module Name: psai
online version: https://platform.openai.com/docs/api-reference/threads/getThread
schema: 2.0.0
---

# Get-OAIThread

## SYNOPSIS
Retrieves information about a specific thread.

## SYNTAX

```
Get-OAIThread [-threadId] <Object> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-OAIThread function retrieves information about a specific thread identified by its thread ID.

## EXAMPLES

### EXAMPLE 1
```
Get-OAIThread -threadId 12345
Retrieves information about the thread with ID 12345.
```

## PARAMETERS

### -threadId
The ID of the thread to retrieve information for.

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

[https://platform.openai.com/docs/api-reference/threads/getThread](https://platform.openai.com/docs/api-reference/threads/getThread)

