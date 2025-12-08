using System;
using System.Net;
using System.Net.Mail;
using Microsoft.SqlServer.Dts.Runtime;

public void Main()
{
    try
    {
        string errorDetails = "";

        // If you created ErrorMessage variable
        if (Dts.Variables.Contains("User::ErrorMessage"))
        {
            errorDetails = Dts.Variables["User::ErrorMessage"].Value.ToString();
        }

        SmtpClient client = new SmtpClient("smtp.office365.com", 587);
        client.EnableSsl = true;
        client.Credentials = new NetworkCredential(
            "your-email@outlook.com",
            "YOUR_APP_PASSWORD"
        );

        MailMessage message = new MailMessage();
        message.From = new MailAddress("your-email@outlook.com");
        message.To.Add("receiver@example.com");
        message.Subject = "❗ SSIS Package FAILED";
        message.Body =
            "Hello Team,\n\n" +
            "Your SSIS package FAILED.\n\n" +
            "Error Details:\n" + errorDetails + "\n\n" +
            "Regards,\nSSIS ETL System";

        client.Send(message);

        Dts.TaskResult = (int)ScriptResults.Success;
    }
    catch (Exception ex)
    {
        Dts.Events.FireError(0, "Email Failure", ex.Message, "", 0);
        Dts.TaskResult = (int)ScriptResults.Failure;
    }
}
