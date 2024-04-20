---
external help file: PSAI-help.xml
Module Name: psai
online version: https://platform.openai.com/docs/api-reference/messages/createMessage
schema: 2.0.0
---

# Out-OAIMessages

## SYNOPSIS
Outputs messages with roles and content.

## SYNTAX

```
Out-OAIMessages [[-Messages] <Object>] [-NoHeader] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Out-OAIMessages function is used to output messages with roles and content.
It accepts an array of messages and an optional switch parameter to exclude the header.

## EXAMPLES

### EXAMPLE 1
```
$messages = @(
    [PSCustomObject]@{
        role = "Info"
        content = [PSCustomObject]@{
            text = [PSCustomObject]@{
                value = "This is an informational message."
            }
        }
    },
    [PSCustomObject]@{
        role = "Warning"
        content = [PSCustomObject]@{
            text = [PSCustomObject]@{
                value = "This is a warning message."
            }
        }
    }
)
```

Out-OAIMessages -Messages $messages

This example demonstrates how to use the Out-OAIMessages function to output messages.

## PARAMETERS

### -Messages
Specifies the array of messages to be output.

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

### -NoHeader
Specifies whether to exclude the header.
By default, the header is included.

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
