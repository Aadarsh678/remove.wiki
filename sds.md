Imports System
Imports System.Net
Imports System.Net.Mail
Imports Microsoft.SqlServer.Dts.Runtime

<Microsoft.SqlServer.Dts.Tasks.ScriptTask.SSISScriptTaskEntryPointAttribute()> _
<System.CLSCompliantAttribute(False)> _
Partial Public Class ScriptMain
    Inherits Microsoft.SqlServer.Dts.Tasks.ScriptTask.VSTARTScriptObjectModelBase

    Public Sub Main()
        Try
            ' -----------------------------
            ' HARDCODED SMTP CONFIGURATION
            ' -----------------------------
            Dim smtpServer As String = "smtp.gmail.com"
            Dim smtpPort As Integer = 587
            Dim smtpUsername As String = "ramgoose4@gmail.com"
            Dim smtpPassword As String = "npmfjqjizbwbxgtr" ' Gmail App Password
            Dim fromAddress As String = "ramgoose4@gmail.com"
            Dim toAddress As String = "adarsh.gautam888@gmail.com"
            Dim subject As String = "Test Email from SSIS"
            Dim body As String = "This is a test email sent from SSIS Script Task using Gmail."

            ' Configure SMTP client
            Dim smtp As New SmtpClient(smtpServer, smtpPort)
            smtp.EnableSsl = True
            smtp.Credentials = New NetworkCredential(smtpUsername, smtpPassword)
            smtp.DeliveryMethod = SmtpDeliveryMethod.Network

            ' Create email
            Dim mail As New MailMessage()
            mail.From = New MailAddress(fromAddress)
            mail.To.Add(toAddress)
            mail.Subject = subject
            mail.Body = body
            mail.IsBodyHtml = False

            ' Send email
            smtp.Send(mail)

            Dts.TaskResult = ScriptResults.Success

        Catch ex As Exception
            ' Log any error inside SSIS
            Dts.Events.FireError(0, "SMTP Email Error", ex.Message, "", 0)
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
