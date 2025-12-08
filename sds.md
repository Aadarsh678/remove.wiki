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
            ' READ VARIABLES FROM SSIS
            ' -----------------------------
            Dim smtpServer As String = Dts.Variables("User::SMTPServer").Value.ToString()
            Dim smtpPort As Integer = CInt(Dts.Variables("User::SMTPPort").Value)
            Dim smtpUsername As String = Dts.Variables("User::SMTPUsername").Value.ToString()
            Dim smtpPassword As String = Dts.Variables("User::SMTPPassword").Value.ToString()
            Dim fromAddress As String = Dts.Variables("User::From").Value.ToString()
            Dim toAddress As String = Dts.Variables("User::To").Value.ToString()
            Dim subject As String = Dts.Variables("User::Subject").Value.ToString()
            Dim body As String = Dts.Variables("User::MessageBody").Value.ToString()

            ' -----------------------------
            ' CONFIGURE SMTP CLIENT
            ' -----------------------------
            Dim smtp As New SmtpClient(smtpServer, smtpPort)
            smtp.EnableSsl = True
            smtp.Credentials = New NetworkCredential(smtpUsername, smtpPassword)
            smtp.DeliveryMethod = SmtpDeliveryMethod.Network

            ' -----------------------------
            ' CREATE EMAIL MESSAGE
            ' -----------------------------
            Dim mail As New MailMessage()
            mail.From = New MailAddress(fromAddress)
            mail.To.Add(toAddress)
            mail.Subject = subject
            mail.Body = body
            mail.IsBodyHtml = False

            ' -----------------------------
            ' SEND EMAIL
            ' -----------------------------
            smtp.Send(mail)

            ' -----------------------------
            ' SUCCESS
            ' -----------------------------
            Dts.TaskResult = ScriptResults.Success

        Catch ex As Exception
            ' -----------------------------
            ' FAILURE HANDLING
            ' -----------------------------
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
