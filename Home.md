response for register api::
success of register
{
  "id": 7,
  "userName": "john_doe",
  "email": "john@example.com",
  "contact": "1234567890",
  "role": "USER"
}
email_already exist:
{
  "code": 409,
  "message": "Data Integrity Violation: Email already exists.",
  "status": "Conflict",
  "timestamp": "2025-11-30T12:30:54.4884765+05:45",
  "data": null
}
contact:exists
{
  "code": 409,
  "message": "Data Integrity Violation: Contact already exists.",
  "status": "Conflict",
  "timestamp": "2025-11-30T12:32:00.4324659+05:45",
  "data": null
}
username exists:{
  "code": 409,
  "message": "Data Integrity Violation: Username already exists.",
  "status": "Conflict",
  "timestamp": "2025-11-30T12:32:36.9225406+05:45",
  "data": null
}
emptyfield
{
  "code": 400,
  "message": "Validation Failed",
  "status": "BadRequest",
  "timestamp": "2025-11-30T12:39:11.486724+05:45",
  "data": [
    "Username is required.",
    "Email is required.",
    "Password is required.",
    "Contact is required."
  ]
}
-------------------------------------------------
login Success:
{
  "id": 7,
  "userName": "john_doe",
  "email": "john@example.com",
  "contact": null,
  "role": "USER"
}
invalid password:
{
  "code": 401,
  "message": "Invalid email or password.",
  "status": "Unauthorized",
  "timestamp": "2025-11-30T12:41:40.6641509+05:45",
  "data": null
}
not registered email
{
  "code": 401,
  "message": "Invalid email or password.",
  "status": "Unauthorized",
  "timestamp": "2025-11-30T12:42:00.8197882+05:45",
  "data": null
}
empty field
{
  "code": 401,
  "message": "Invalid email or password.",
  "status": "Unauthorized",
  "timestamp": "2025-11-30T12:42:23.8233393+05:45",
  "data": null
}
promote:non admin tries to promote 
{
  "code": 403,
  "status": "Forbidden",
  "message": "You do not have permission to access this resource.",
  "timestamp": "2025-11-30T07:11:25.8782243Z"
}
same for demote as well
promote user not found:
{
  "code": 404,
  "message": "User not found.",
  "status": "NotFound",
  "timestamp": "2025-11-30T12:58:45.3783098+05:45",
  "data": null
}
promote success:
{
  "id": 2,
  "userName": "adarsh",
  "role": "ADMIN"
}
demote success:
{
  "id": 2,
  "userName": "adarsh",
  "role": "USER"
}
user already admin:
{
  "code": 500,
  "message": "IllegalStateException: User is already an admin.",
  "status": "InternalServerError",
  "timestamp": "2025-11-30T13:00:15.719054+05:45",
  "data": null
}
already user for demote:
{
  "code": 500,
  "message": "IllegalStateException: User is not an admin and cannot be demoted.",
  "status": "InternalServerError",
  "timestamp": "2025-11-30T13:00:34.8044576+05:45",
  "data": null
}
-----------------------------------------------------------------------------------------
{{{{{{Posts}}}}}}}
post success creation 
{
  "id": 9,
  "title": "Cannot login to system",
  "description": "User reports unable to login using correct credentials",
  "postType": "ISSUE",
  "status": "DRAFT",
  "creatorId": 7,
  "creator": "john_doe",
  "assignee": null,
  "createdAt": "2025-11-30T07:20:57.8428241Z"
}
empty field :
{
  "code": 400,
  "message": "Validation Failed",
  "status": "BadRequest",
  "timestamp": "2025-11-30T13:26:28.7611821+05:45",
  "data": [
    "Title cannot be empty"
  ]
}
namespace IssueManagementSystem.Application.DTOs
{
    public class AuthDtos
    {
        public class RegisterRequestDto
        {
            public string UserName { get; set; }
            public string Email { get; set; }
            public string Password { get; set; }
            public string Contact {  get; set; }
        }

        public class RegisterResponseDto {
            public int Id { get; set; }
            public string UserName { get; set; }
            public string Email { get; set; }
            public string Contact { get; set; }
            public string Role { get; set; }
        }

        public class PromoteRequestDto
        {
            public int id { get; set; }

        }

        public class LoginRequestDto
        {
            public string Email { get; set; }
            public string Password { get; set; }
        }
        public class AuthResponseDto
        {
            public int Id { get; set; }
            public string UserName { get; set; }
            public string Email { get; set; }
            public string Contact { get; set; }
            public string Role { get; set; }
        }
    }
}
namespace IssueManagementSystem.Application.DTOs
{
    public static class CommentDtos
    {
        public class CreateCommentRequest
        {
            public int PostId { get; set; }     
            public string Content { get; set; } = null!;
        }
        public class UpdateCommentRequest
        {
            public string Content { get; set; } = null!;
        }

        // Response DTO for returning comment info
        public class CommentResponse
        {
            public int Id { get; set; }
            public int PostId { get; set; }
            public int AuthorId { get; set; }
            public string Author { get; set; } = null!;
            public string Content { get; set; } = null!;
            public DateTime CreatedAt { get; set; }
        }
    }
}
using System.ComponentModel;
using System.Text.Json.Serialization;

namespace IssueManagementSystem.Application.DTOs
{
    public class ErrorResponse
    {
        [JsonPropertyName("code")]
        public int Code { get; set; }

        [JsonPropertyName("message")]
        public string Message { get; set; }

        [JsonPropertyName("status")]
        public string Status { get; set; }

        [JsonPropertyName("timestamp")]
        public DateTime Timestamp { get; set; } = DateTime.Now;
        [JsonPropertyName("data")]
        public object? Data { get; set; }
    }
}
using IssueManagementSystem.Domain.Enums;

namespace IssueManagementSystem.Application.DTOs
{
    public class PostDtos
    {
        public class CreatePostRequest
        {
            public PostType PostType { get; set; }
            public string Title { get; set; } = null!;
            public string Description { get; set; } = null!;
        }

        public class UpdatePostRequest
        {
            public PostType PostType { get; set; }
            public string? Title { get; set; }
            public string? Description { get; set; }
        }

        public class ChangePostStatusRequest
        {
            public int Id { get; set; }
        }

        public class PostResponse
        {
            public int Id { get; set; }
            public string Title { get; set; } = null!;
            public string Description { get; set; } = null!;
            public string PostType { get; set; } = null!;
            public string Status { get; set; } = null!;
            public int CreatorId { get; set; }
            public string Creator { get; set; } = null!;
            public string? Assignee { get; set; }
            public DateTime CreatedAt { get; set; }
        }

        public class PostStatisticsDto
        {
            public int TotalActiveUsers { get; set; }
            public int TotalApprovedPosts { get; set; }
            public int TotalRejectedPosts { get; set; }
            public int TotalPendingPosts { get; set; }
            public int TotalClosedPosts { get; set; }
        }
    }
}
using IssueManagementSystem.Domain.Enums;
using System.Globalization;

namespace IssueManagementSystem.Application.DTOs
{
    public class UserDtos
    {
        public int Id { get; set; }
        public string UserName { get; set; } = null!;
        public string Email { get; set; } = null!;
        public string Contact {  get; set; } = null!;
        public UserRole Role { get; set; }
    }
}
------------------java:
package com.IMS.IssueManagementSystem.DTO;

import lombok.AllArgsConstructor;
import lombok.Data;

import java.time.LocalDateTime;
import java.util.List;

public class CommentDtos {
    @Data
    public static class CreateCommentRequest {
        private Long postId;
        private String content;
    }

    @Data
    public static class UpdateCommentRequest {
        private String content;
    }

    @AllArgsConstructor
    @Data
    public static class CommentResponse {
        private Long id;
        private String content;
        private Long postId;
        private String createdBy;
        private LocalDateTime createdAt;
    }

    @AllArgsConstructor
    @Data
    public static class Response {
        private int code;
        private String message;
        private String status;
        private LocalDateTime timestamp;
        private CommentResponse commentResponse;  // Single comment response
        private List<CommentResponse> commentResponses;  // List of comment responses

        // Constructor for single comment response
        public Response(int code, String message, String status, LocalDateTime timestamp, CommentResponse commentResponse) {
            this.code = code;
            this.message = message;
            this.status = status;
            this.timestamp = timestamp;
            this.commentResponse = commentResponse;
            this.commentResponses = null;  // Null because we're returning a single comment
        }

        // Constructor for list of comment responses
        public Response(int code, String message, String status, LocalDateTime timestamp, List<CommentResponse> commentResponses) {
            this.code = code;
            this.message = message;
            this.status = status;
            this.timestamp = timestamp;
            this.commentResponse = null;  // Null because we're returning a list of comments
            this.commentResponses = commentResponses;
        }
        public Response(int code, String message, String status, LocalDateTime timestamp) {
            this.code = code;
            this.message = message;
            this.status = status;
            this.timestamp = timestamp;
        }
    }

}
package com.IMS.IssueManagementSystem.DTO;

import com.IMS.IssueManagementSystem.Model.enums.PostType;
import jakarta.validation.constraints.NotEmpty;
import jakarta.validation.constraints.NotNull;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

public class PostDtos {

    @Data
    @AllArgsConstructor
    public static class UserResponse {
        private Long id;
        private String username;
        private String email;
        private String contact;
    }

    @Data
    @AllArgsConstructor
    public static class PostResponse {
        private Long id;
        private String title;
        private String description;
        private String postType;
        private String status;
        private LocalDateTime createdAt;
        private LocalDateTime updatedAt;
        private UserResponse createdBy;

    }

    @Data
    public static class CreateRequest {
        private PostType postType;
        private String title;
        private String description;
    }

    @Data
    public static class UpdateRequest {
        private PostType postType;
        private String title;
        private String description;
    }

    @Data
    public static class StatusUpdateRequest {
        private String status;
    }

    @Data
    @AllArgsConstructor
    public static class Response {
        private int code;
        private String message;
        private String status;
        private PostResponse data;
    }

    @Data
    @AllArgsConstructor
    public static class ChangePostStatusRequest {
        @NotNull
        private Long id;
    }

    @Data
    @AllArgsConstructor
    @NoArgsConstructor
    public static class PostStatisticsDto {
        private int totalActiveUsers;
        private int totalApprovedPosts;
        private int totalRejectedPosts;
        private int totalPendingPosts;
        private int totalClosedPosts;
    }
}
package com.IMS.IssueManagementSystem.DTO;

import com.fasterxml.jackson.annotation.JsonFormat;
import jakarta.validation.constraints.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.Getter;
import lombok.Setter;
import java.time.LocalDateTime;

import java.util.Date;
import java.util.List;

@Getter
@Setter
public class UserDtos {

    // Register request DTO
    @Data
    public static class RegisterRequest {
        private String userName;
        private String password;
        private String email;
        private String contact;
    }

    // Register response DTO
    @Data
    @AllArgsConstructor
    public static class RegisterResponse {
        private int code;
        private String message;
        private String status;

        @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd HH:mm:ss")
        private Date timestamp;

        private Data data;

        @Getter
        @Setter
        @AllArgsConstructor
        public static class Data {
            private Long id;
            private String userName;
            private String email;
            private List<String> roleNames;
            private String contact;
        }
    }

    // Login request DTO
    @Data
    public static class LoginRequest {
        private String email;
        private String password;
    }

    // Login response DTO
    @Data
    @AllArgsConstructor
    public static class LoginResponse {
        private int code;
        private String message;
        private String status;

        @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd HH:mm:ss")
        private Date timestamp;

        private Data data;

        @Getter
        @Setter
        @AllArgsConstructor
        public static class Data {
            private Long id;
            private String userName;
            private String email;
            private List<String> roleNames;
            private String contact;
        }
    }

    @Data
    @AllArgsConstructor
    @Setter
    @Getter
    public static class UserListResponse {
        private String userName;
        private String email;
        private List<String> roleNames;
        private String contact;
    }

    @Data
    @AllArgsConstructor
    public static class PromoteResponse {
        private int code;
        private String message;
        private String status;
        private LocalDateTime timestamp;
    }

    @Data
    @AllArgsConstructor
    public static class ChangeUserRoleRequest {
        @NotNull
        private Long id;
    }
}
error are like this using System.ComponentModel;
using System.Text.Json.Serialization;

namespace IssueManagementSystem.Application.DTOs
{
    public class ErrorResponse
    {
        [JsonPropertyName("code")]
        public int Code { get; set; }

        [JsonPropertyName("message")]
        public string Message { get; set; }

        [JsonPropertyName("status")]
        public string Status { get; set; }

        [JsonPropertyName("timestamp")]
        public DateTime Timestamp { get; set; } = DateTime.Now;
        [JsonPropertyName("data")]
        public object? Data { get; set; }
    }
}
