using System;
using System.Collections.Generic;
using System.Text.Json.Serialization;

namespace IssueManagementSystem.Application.DTOs
{
    // -------- Auth / User DTOs --------
    public class AuthDtos
    {
        // Register Request DTO
        public class RegisterRequest
        {
            [JsonPropertyName("userName")]
            public string UserName { get; set; } = null!;

            [JsonPropertyName("password")]
            public string Password { get; set; } = null!;

            [JsonPropertyName("email")]
            public string Email { get; set; } = null!;

            [JsonPropertyName("contact")]
            public string Contact { get; set; } = null!;
        }

        // Register Response DTO
        public class RegisterResponse
        {
            [JsonPropertyName("code")]
            public int Code { get; set; }

            [JsonPropertyName("message")]
            public string Message { get; set; } = null!;

            [JsonPropertyName("status")]
            public string Status { get; set; } = null!;

            [JsonPropertyName("timestamp")]
            public DateTime Timestamp { get; set; } = DateTime.Now;

            [JsonPropertyName("data")]
            public DataDto? Data { get; set; }

            public class DataDto
            {
                [JsonPropertyName("id")]
                public long Id { get; set; }

                [JsonPropertyName("userName")]
                public string UserName { get; set; } = null!;

                [JsonPropertyName("email")]
                public string Email { get; set; } = null!;

                [JsonPropertyName("roleNames")]
                public List<string>? RoleNames { get; set; }

                [JsonPropertyName("contact")]
                public string Contact { get; set; } = null!;
            }
        }

        // Login Request DTO
        public class LoginRequest
        {
            [JsonPropertyName("email")]
            public string Email { get; set; } = null!;

            [JsonPropertyName("password")]
            public string Password { get; set; } = null!;
        }

        // Login Response DTO
        public class LoginResponse
        {
            [JsonPropertyName("code")]
            public int Code { get; set; }

            [JsonPropertyName("message")]
            public string Message { get; set; } = null!;

            [JsonPropertyName("status")]
            public string Status { get; set; } = null!;

            [JsonPropertyName("timestamp")]
            public DateTime Timestamp { get; set; } = DateTime.Now;

            [JsonPropertyName("data")]
            public DataDto? Data { get; set; }

            public class DataDto
            {
                [JsonPropertyName("id")]
                public long Id { get; set; }

                [JsonPropertyName("userName")]
                public string UserName { get; set; } = null!;

                [JsonPropertyName("email")]
                public string Email { get; set; } = null!;

                [JsonPropertyName("roleNames")]
                public List<string>? RoleNames { get; set; }

                [JsonPropertyName("contact")]
                public string Contact { get; set; } = null!;
            }
        }

        // Promote/Demote Request
        public class ChangeUserRoleRequest
        {
            [JsonPropertyName("id")]
            public long Id { get; set; }
        }

        // Promote/Demote Response
        public class PromoteResponse
        {
            [JsonPropertyName("code")]
            public int Code { get; set; }

            [JsonPropertyName("message")]
            public string Message { get; set; } = null!;

            [JsonPropertyName("status")]
            public string Status { get; set; } = null!;

            [JsonPropertyName("timestamp")]
            public DateTime Timestamp { get; set; } = DateTime.Now;
        }

        // User List Response
        public class UserListResponse
        {
            [JsonPropertyName("userName")]
            public string UserName { get; set; } = null!;

            [JsonPropertyName("email")]
            public string Email { get; set; } = null!;

            [JsonPropertyName("roleNames")]
            public List<string>? RoleNames { get; set; }

            [JsonPropertyName("contact")]
            public string Contact { get; set; } = null!;
        }
    }

    // -------- Post DTOs --------
    public class PostDtos
    {
        public class CreateRequest
        {
            [JsonPropertyName("postType")]
            public string PostType { get; set; } = null!;

            [JsonPropertyName("title")]
            public string Title { get; set; } = null!;

            [JsonPropertyName("description")]
            public string Description { get; set; } = null!;
        }

        public class UpdateRequest
        {
            [JsonPropertyName("postType")]
            public string PostType { get; set; } = null!;

            [JsonPropertyName("title")]
            public string Title { get; set; } = null!;

            [JsonPropertyName("description")]
            public string Description { get; set; } = null!;
        }

        public class ChangePostStatusRequest
        {
            [JsonPropertyName("id")]
            public long Id { get; set; }
        }

        public class PostResponse
        {
            [JsonPropertyName("id")]
            public long Id { get; set; }

            [JsonPropertyName("title")]
            public string Title { get; set; } = null!;

            [JsonPropertyName("description")]
            public string Description { get; set; } = null!;

            [JsonPropertyName("postType")]
            public string PostType { get; set; } = null!;

            [JsonPropertyName("status")]
            public string Status { get; set; } = null!;

            [JsonPropertyName("createdAt")]
            public DateTime CreatedAt { get; set; }

            [JsonPropertyName("updatedAt")]
            public DateTime? UpdatedAt { get; set; }

            [JsonPropertyName("createdBy")]
            public UserResponse? CreatedBy { get; set; }

            [JsonPropertyName("assignee")]
            public string? Assignee { get; set; }

            public class UserResponse
            {
                [JsonPropertyName("id")]
                public long Id { get; set; }

                [JsonPropertyName("username")]
                public string Username { get; set; } = null!;

                [JsonPropertyName("email")]
                public string Email { get; set; } = null!;

                [JsonPropertyName("contact")]
                public string Contact { get; set; } = null!;
            }
        }

        public class Response
        {
            [JsonPropertyName("code")]
            public int Code { get; set; }

            [JsonPropertyName("message")]
            public string Message { get; set; } = null!;

            [JsonPropertyName("status")]
            public string Status { get; set; } = null!;

            [JsonPropertyName("data")]
            public PostResponse? Data { get; set; }
        }

        public class PostStatisticsDto
        {
            [JsonPropertyName("totalActiveUsers")]
            public int TotalActiveUsers { get; set; }

            [JsonPropertyName("totalApprovedPosts")]
            public int TotalApprovedPosts { get; set; }

            [JsonPropertyName("totalRejectedPosts")]
            public int TotalRejectedPosts { get; set; }

            [JsonPropertyName("totalPendingPosts")]
            public int TotalPendingPosts { get; set; }

            [JsonPropertyName("totalClosedPosts")]
            public int TotalClosedPosts { get; set; }
        }
    }

    // -------- Comment DTOs --------
    public class CommentDtos
    {
        public class CreateCommentRequest
        {
            [JsonPropertyName("postId")]
            public long PostId { get; set; }

            [JsonPropertyName("content")]
            public string Content { get; set; } = null!;
        }

        public class UpdateCommentRequest
        {
            [JsonPropertyName("content")]
            public string Content { get; set; } = null!;
        }

        public class CommentResponse
        {
            [JsonPropertyName("id")]
            public long Id { get; set; }

            [JsonPropertyName("postId")]
            public long PostId { get; set; }

            [JsonPropertyName("createdBy")]
            public string CreatedBy { get; set; } = null!;

            [JsonPropertyName("content")]
            public string Content { get; set; } = null!;

            [JsonPropertyName("createdAt")]
            public DateTime CreatedAt { get; set; }
        }

        public class Response
        {
            [JsonPropertyName("code")]
            public int Code { get; set; }

            [JsonPropertyName("message")]
            public string Message { get; set; } = null!;

            [JsonPropertyName("status")]
            public string Status { get; set; } = null!;

            [JsonPropertyName("timestamp")]
            public DateTime Timestamp { get; set; } = DateTime.Now;

            [JsonPropertyName("commentResponse")]
            public CommentResponse? CommentResponse { get; set; }

            [JsonPropertyName("commentResponses")]
            public List<CommentResponse>? CommentResponses { get; set; }

            public Response(int code, string message, string status, DateTime timestamp, CommentResponse commentResponse)
            {
                Code = code;
                Message = message;
                Status = status;
                Timestamp = timestamp;
                CommentResponse = commentResponse;
                CommentResponses = null;
            }

            public Response(int code, string message, string status, DateTime timestamp, List<CommentResponse> commentResponses)
            {
                Code = code;
                Message = message;
                Status = status;
                Timestamp = timestamp;
                CommentResponses = commentResponses;
                CommentResponse = null;
            }

            public Response(int code, string message, string status, DateTime timestamp)
            {
                Code = code;
                Message = message;
                Status = status;
                Timestamp = timestamp;
            }
        }
    }

    // -------- Error DTO --------
    public class ErrorResponse
    {
        [JsonPropertyName("code")]
        public int Code { get; set; }

        [JsonPropertyName("message")]
        public string Message { get; set; } = null!;

        [JsonPropertyName("status")]
        public string Status { get; set; } = null!;

        [JsonPropertyName("timestamp")]
        public DateTime Timestamp { get; set; } = DateTime.Now;

        [JsonPropertyName("data")]
        public object? Data { get; set; }
    }
}
