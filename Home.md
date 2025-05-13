# Welcome to the SensitiveWordsAPI wiki!

Welcome to the official documentation for the SensitiveWordsAPI - a lightweight, scalable .NET 8 microservice designed to sanitize text by filtering out sensitive words (such as SQL keywords or profanity). This API is built using C#, ASP.NET Core, Dapper, and MSSQL, and follows Clean Architecture principles.

# Purpose
The goal of this service is to provide a secure, extensible, and testable API that can:

Sanitize strings against a predefined sensitive word list.

Be integrated into larger platforms or used as a standalone microservice.

Be hosted and deployed via Azure or AWS.