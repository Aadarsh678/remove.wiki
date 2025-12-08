#Region "Help:  Introduction to the script task"
'The Script Task allows you to perform virtually any operation that can be accomplished in
'a .Net application within the context of an Integration Services control flow. 

'Expand the other regions which have "Help" prefixes for examples of specific ways to use
'Integration Services features within this script task.
#End Region

Imports System.Net
Imports System.Net.Mail

'ScriptMain is the entry point class of the script.  Do not change the name, attributes,
'or parent of this class.
<Microsoft.SqlServer.Dts.Tasks.ScriptTask.SSISScriptTaskEntryPointAttribute()> _
<System.CLSCompliantAttribute(False)> _
Partial Public Class ScriptMain
    Inherits Microsoft.SqlServer.Dts.Tasks.ScriptTask.VSTARTScriptObjectModelBase

#Region "Help:  Using Integration Services variables and parameters in a script"
#End Region

#Region "Help:  Firing Integration Services events from a script"
#End Region

#Region "Help:  Using Integration Services connection managers in a script"
#End Region

    Public Sub Main()

        Try
            ' -----------------------------
            ' OUTLOOK SMTP CONFIGURATION
            ' -----------------------------
            Dim smtpClient As New SmtpClient()
            Dim email As New MailMessage()

            smtpClient.UseDefaultCredentials = False

            ' Read variables from SSIS package
            Dim SMTPUsername As String = Dts.Variables("User::SMTPUsername").Value.ToString()
            Dim SMTPPassword As String = Dts.Variables("User::SMTPPassword").Value.ToString()
            Dim SMTPPort As Integer = CInt(Dts.Variables("User::SMTPPort").Value)
            Dim SMTPServer As String = Dts.Variables("User::SMTPServer").Value.ToString()

            ' Outlook SMTP settings
            smtpClient.Credentials = New NetworkCredential(SMTPUsername, SMTPPassword)
            smtpClient.Port = SMTPPort      ' 587 for Outlook
            smtpClient.EnableSsl = True     ' Outlook requires SSL/TLS
            smtpClient.Host = SMTPServer    ' smtp.office365.com

            ' -----------------------------
            ' EMAIL MESSAGE
            ' -----------------------------
            email.From = New MailAddress(Dts.Variables("User::From").Value.ToString())
            email.To.Add(Dts.Variables("User::To").Value.ToString())
            email.Subject = Dts.Variables("User::Subject").Value.ToString()
            email.IsBodyHtml = False
            email.Body = Dts.Variables("User::MessageBody").Value.ToString()

            ' SEND EMAIL
            smtpClient.Send(email)

            Dts.TaskResult = ScriptResults.Success

        Catch ex As Exception
            ' Log the error in SSIS
            Dts.Events.FireError(0, "Email Send Failure", ex.Message, "", 0)
            Dts.TaskResult = ScriptResults.Failure
        End Try

    End Sub

#Region "ScriptResults declaration"
    Enum ScriptResults
        Success = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Success
        Failure = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Failure
    End Enum
#End Region

End Class
