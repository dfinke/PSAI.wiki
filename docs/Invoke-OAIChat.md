---
external help file: PSAI-help.xml
Module Name: psai
online version: https://platform.openai.com/docs/api-reference/threads/getThread
schema: 2.0.0
---

# Invoke-OAIChat

## SYNOPSIS
Invokes an AI chat assistant to answer user questions.

## SYNTAX

```
Invoke-OAIChat [[-Instructions] <Object>] [[-UserInput] <Object>] [[-model] <Object>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Invoke-OAIChat function is used to interact with an AI chat assistant.
It takes user input as a parameter and returns the assistant's response.

## EXAMPLES

### EXAMPLE 1
```
Invoke-OAIChat -UserInput "What is the weather today?"
Invokes the AI chat assistant with the specified user input and returns the assistant's response.
```

### EXAMPLE 2
```
'show even numbers' | ai -Instructions 'use powershell, just code, no explanation'
```

### EXAMPLE 3
```
git status | ai 'write a detailed commit message'
```

## PARAMETERS

### -Instructions
{{ Fill Instructions Description }}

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

### -UserInput
Specifies the user input to be processed by the AI chat assistant.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -model
Specifies the model to be used by the AI chat assistant.
Valid values are 'gpt-4', 'gpt-3.5-turbo', 'gpt-3.5-turbo-16k', 'gpt-4-1106-preview', 'gpt-4-turbo-preview', and 'gpt-3.5-turbo-1106'.
The default value is 'gpt-3.5-turbo'.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: Gpt-3.5-turbo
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

### System.String
## OUTPUTS

### System.String
## NOTES
This function requires the New-OAIAssistant, New-OAIThreadQuery, Wait-OAIOnRun, and Get-OAIMessage functions to be available in the current session.

## RELATED LINKS
