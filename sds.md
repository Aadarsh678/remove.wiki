 Try
        ' Read variables
        Dim smtpServer As String = Dts.Variables("User::SMTPServer").Value.ToString()
        Dim smtpPort As Integer = CInt(Dts.Variables("User::SMTPPort").Value)
        Dim smtpUsername As String = Dts.Variables("User::SMTPUsername").Value.ToString()
        Dim smtpPassword As String = Dts.Variables("User::SMTPPassword").Value.ToString()
        Dim fromAddress As String = Dts.Variables("User::From").Value.ToString()
        Dim toAddress As String = Dts.Variables("User::To").Value.ToString()
        Dim subject As String = Dts.Variables("User::Subject").Value.ToString()
        Dim body As String = Dts.Variables("User::MessageBody").Value.ToString()

        ' Configure SMTP client
        Dim smtp As New System.Net.Mail.SmtpClient(smtpServer, smtpPort)
        smtp.EnableSsl = True
        smtp.Credentials = New System.Net.NetworkCredential(smtpUsername, smtpPassword)
        smtp.DeliveryMethod = System.Net.Mail.SmtpDeliveryMethod.Network

        ' Create email
        Dim mail As New System.Net.Mail.MailMessage()
        mail.From = New System.Net.Mail.MailAddress(fromAddress)
        mail.To.Add(toAddress)
        mail.Subject = subject
        mail.Body = body
        mail.IsBodyHtml = False

        ' Send email
        smtp.Send(mail)

        Dts.TaskResult = ScriptResults.Success

    Catch ex As Exception
        Dts.Events.FireError(0, "SMTP Email Error", ex.Message, "", 0)
        Dts.TaskResult = ScriptResults.Failure
    End Try