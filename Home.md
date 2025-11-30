import { Component, Input, Output, EventEmitter, OnInit } from "@angular/core";
import { CommonModule } from "@angular/common";
import { ReactiveFormsModule, FormBuilder, FormGroup, Validators } from "@angular/forms";
import { CommentService } from "../../../core/services";
import { CommentApiResponse, PostComment, User } from "../../../shared";
import { MatButtonModule } from '@angular/material/button';
import { MatIconModule } from '@angular/material/icon';
import { ChangeDetectorRef } from '@angular/core';
import { Auth } from "../../../core/services";

@Component({
  selector: "app-comments",
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule, MatIconModule, MatButtonModule],
  templateUrl: "./comments.html",
  styleUrls: ["./comments.scss"],
})
export class Comments implements OnInit {
  @Input() postId!: number;
  @Output() commentAdded = new EventEmitter<PostComment>();
  @Output() commentUpdated = new EventEmitter<PostComment>();
  
  addForm: FormGroup;        // Form for adding a new comment
  editForm: FormGroup;       // Form for editing a comment
  comments: PostComment[] = [];
  visibleComments: PostComment[] = [];
  loading = false;
  showAllComments = false;
  user: User | null = null;
  
  isEditMode: boolean = false;         // Flag to track edit mode
  editingComment: PostComment | null = null; // Current comment being edited

  constructor(
    private fb: FormBuilder,
    private authService: Auth,
    private commentService: CommentService,
    private cdr: ChangeDetectorRef 
  ) {
    // Form for adding a new comment
    this.addForm = this.fb.group({
      content: ["", [Validators.required, Validators.minLength(5)]],
    });

    // Form for editing a comment
    this.editForm = this.fb.group({
      content: ["", [Validators.required, Validators.minLength(5)]],
    });
  }

  ngOnInit(): void {
    this.loadComments();
    this.user = this.authService.getCurrentUser();
  }

  loadComments(): void {
  this.commentService.getCommentsByPost(this.postId).subscribe({
    next: (data:CommentApiResponse) => {
      // Check if we have a single comment or an array of comments
      const commentsFromResponse = data.commentResponses || (data.commentResponse ? [data.commentResponse] : []);
      
      // Sort comments by date
      this.comments = this.sortCommentsByDate(commentsFromResponse);
      
      // Update visible comments
      this.updateVisibleComments();
    },
    error: (err) => console.error("Error loading comments:", err),
  });
}

  

  

sortCommentsByDate(comments: PostComment[] | null | undefined): PostComment[] {
  // Ensure comments is an array before sorting
  if (!Array.isArray(comments)) {
    console.warn('sortCommentsByDate: Expected an array, received:', comments);
    return [];
  }

  return comments.sort((a, b) => {
    const dateA = new Date(a.createdAt).getTime();
    const dateB = new Date(b.createdAt).getTime();
    return dateB - dateA; // Descending order (latest first)
  });
}



  // onSubmitAddComment(): void {
  //   if (this.addForm.invalid || !this.postId) return;

  //   this.loading = true;

  //   this.commentService
  //     .addComment({
  //       content: this.addForm.value.content,
  //       postId: this.postId,
  //     })
  //     .subscribe({
  //       next: (comment) => {
  //         this.comments.push(comment);
  //         this.commentAdded.emit(comment);
  //         this.addForm.reset();
  //         this.loading = false;
  //         this.updateVisibleComments();
  //         this.cdr.markForCheck(); // Trigger change detection
  //       },
  //       error: (err) => {
  //         console.error("Error adding comment:", err);
  //         this.loading = false;
  //       },
  //     });
  // }
  onSubmitAddComment(): void {
  if (this.addForm.invalid || !this.postId) return;

  this.loading = true;

  this.commentService
    .addComment({
      content: this.addForm.value.content,
      postId: this.postId,
    })
    .subscribe({
      next: (comment) => {
        // Add the new comment to the top of the array
        this.comments.unshift(comment);

        // Sort comments by createdAt to ensure the newest comment is on top
        this.comments = this.sortCommentsByDate(this.comments);

        // Emit the newly added comment to parent
        this.commentAdded.emit(comment);

        // Reset the form and stop loading
        this.addForm.reset();
        this.loading = false;

        // Update the visible comments based on current filter
        this.updateVisibleComments();
        this.cdr.markForCheck(); // Trigger change detection
      },
      error: (err) => {
        console.error("Error adding comment:", err);
        this.loading = false;
      },
    });
}


  onSubmitEditComment(): void {
    if (this.editForm.invalid || !this.editingComment) return;

    this.loading = true;

    this.commentService
      .updateComment(this.editingComment.id, { content: this.editForm.value.content })
      .subscribe({
        next: (updatedComment) => {
          const index = this.comments.findIndex(c => c.id === updatedComment.id);
          if (index > -1) {
            this.comments[index] = updatedComment;
            this.commentUpdated.emit(updatedComment); // Emit the updated comment
            this.cancelEdit();
            this.loadComments()
          }
          this.loading = false;
        },
        error: (err) => {
          console.error("Error updating comment:", err);
          this.loading = false;
        },
      });
  }

  deleteComment(id: number): void {
    if (confirm("Are you sure you want to delete this comment?")) {
      this.commentService.deleteComment(id).subscribe({
        next: () => {
          this.comments = this.comments.filter((c) => c.id !== id);
          this.updateVisibleComments();
        },
        error: (err) => console.error("Error deleting comment:", err),
      });
    }
  }

  updateVisibleComments(): void {
  this.visibleComments = this.showAllComments ? this.comments : this.comments.slice(0, 2);
}


  toggleComments(): void {
    this.showAllComments = !this.showAllComments;
    this.updateVisibleComments();
  }

  formatDate(date: string): string {
    return new Date(date).toLocaleDateString();
  }

  // Start editing a comment
  editComment(comment: PostComment): void {
    this.isEditMode = true;
    this.editingComment = comment;
    this.editForm.setValue({ content: comment.content });
  }

  isCreator(comment: PostComment): boolean {
    return !!(this.user && comment.createdBy.id === this.user.id);
  }



  // Cancel the edit mode
  cancelEdit(): void {
    this.isEditMode = false;
    this.editingComment = null;
    this.editForm.reset();
  }

  getFieldError(fieldName: string): string | null {
    const field = this.addForm.get(fieldName) || this.editForm.get(fieldName);
    if (!field || !field.errors || !field.touched) return null;

    if (field.errors["required"]) return `${fieldName.charAt(0).toUpperCase() + fieldName.slice(1)} is required`;
    if (field.errors["minlength"])
      return `${fieldName.charAt(0).toUpperCase() + fieldName.slice(1)} must be at least ${field.errors["minlength"].requiredLength} characters`;

    return null;
  }

  isAdmin(): boolean {
    return this.authService.isAdmin();
  }
}
<div class="comments-container">
  <form [formGroup]="addForm" (ngSubmit)="onSubmitAddComment()" class="add-comment-form">
    <div class="form-group">
      <textarea
        id="content"
        formControlName="content"
        placeholder="Write a comment..."
        rows="1"
        class="form-input"
      ></textarea>
      <span class="error-text" *ngIf="getFieldError('content')">
        {{ getFieldError('content') }}
      </span>
    </div>

    <button
      type="submit"
      [disabled]="addForm.invalid || loading"
      class="btn btn-primary"
    >
      {{ loading ? 'Posting...' : 'Post' }}
    </button>
  </form>

  <!-- Comments List -->
  <div class="comments-list">
    <div *ngIf="comments.length > 0">
      <div *ngFor="let comment of visibleComments" class="comment-item">
        <div class="comment-header">
          <mat-icon>account_circle</mat-icon>
          <div class="comment-author">
            <span>{{comment.createdBy.username || 'Anonymous' }}</span>
          </div>
        </div>

        <!-- Display comment content or show edit form if in edit mode -->
        <div *ngIf="!isEditMode || editingComment?.id !== comment.id" class="comment-content">
          {{ comment.content }}
        </div>

        <!-- Edit Comment Form -->
        <div *ngIf="isEditMode && editingComment?.id === comment.id">
          <form [formGroup]="editForm" (ngSubmit)="onSubmitEditComment()">
            <textarea
              formControlName="content"
              placeholder="Edit your comment..."
              rows="1"
              class="form-input"
            ></textarea>
            <span class="error-text" *ngIf="getFieldError('content')">
              {{ getFieldError('content') }}
            </span>

            <button
              type="submit"
              [disabled]="editForm.invalid || loading"
              class="btn btn-primary"
            >
              {{ loading ? 'Updating...' : 'Update' }}
            </button>

            <button
              type="button"
              (click)="cancelEdit()"
              class="btn btn-secondary"
            >
              Cancel
            </button>
          </form>
        </div>

        <!-- Comment Footer -->
        <div class="comment-meta">
          <span class="comment-time">{{ comment.createdAt }}</span>
          
          <!-- Edit and Delete Buttons -->
          <div class="comment-actions">
            <button *ngIf="!isEditMode && isCreator(comment)" (click)="editComment(comment)" class="btn-edit">
              <mat-icon>edit</mat-icon>
            </button>
            <button *ngIf="isCreator(comment) || isAdmin()" (click)="deleteComment(comment.id)" class="btn-delete">
              <mat-icon>delete</mat-icon>
            </button>
          </div>
        </div>
      </div>

      <!-- See More/Less Comments Button -->
      <button *ngIf="comments.length > 2" (click)="toggleComments()" class="see-more-btn">
        {{ showAllComments ? 'See less comments' : 'See more comments' }}
      </button>
    </div>

    <p *ngIf="comments.length === 0" class="no-comments">
      No comments yet. Be the first to comment!
    </p>
  </div>
</div>
// Represents a user (creator) of a comment
export interface CommentUser {
  id: number;
  username: string;
  email: string;
  contact: string;
}

// Represents a single comment
export interface PostComment {
  id: number;         // Comment ID
  postId: number;     // Associated post ID
  createdBy: CommentUser;  // Author of the comment (User object)
  content: string;    // Content of the comment
  createdAt: Date;    // Creation date of the comment (Converted to Date object)
}

// Request to create a new comment
export interface CreateCommentRequest {
  content: string;
  postId: number;
}

// Request to update an existing comment
export interface UpdateCommentRequest {
  content: string;
}

// This interface models the response returned from the backend
export interface CommentResponse {
  id: number;           // Comment ID (long in the backend, but it's safe to use number in TypeScript)
  postId: number;       // Associated post ID (long in the backend)
  createdBy: CommentUser;  // User object for the creator of the comment
  content: string;      // Content of the comment
  createdAt: Date;    // Created at (ISO string format from the API)
}

// The response that contains either a single comment or an array of comments
export interface CommentApiResponse {
  code: number;              // Status code (200, 500, etc.)
  message: string;           // Message related to the response
  status: string;            // Response status (e.g., "Success")
  timestamp: Date;         // Timestamp of the response
  commentResponse?: CommentResponse | null;  // A single comment (optional)
  commentResponses?: CommentResponse[] | null;  // Multiple comments (optional)
}
using System.Text.Json.Serialization;
using System;

namespace IssueManagementSystem.Application.DTOs
{
    public class CommentDtos
    {
        // Represents user data for createdBy field
        public class UserResponse
        {
            [JsonPropertyName("id")]
            public int Id { get; set; }

            [JsonPropertyName("username")]
            public string Username { get; set; } = null!;

            [JsonPropertyName("email")]
            public string Email { get; set; } = null!;

            [JsonPropertyName("contact")]
            public string Contact { get; set; } = null!;
        }

        // CreateCommentRequest is unchanged, no changes needed
        public class CreateCommentRequest
        {
            [JsonPropertyName("postId")]
            public int PostId { get; set; }

            [JsonPropertyName("content")]
            public string Content { get; set; } = null!;
        }

        // UpdateCommentRequest is unchanged
        public class UpdateCommentRequest
        {
            [JsonPropertyName("content")]
            public string Content { get; set; } = null!;
        }

        // CommentResponse now includes a UserResponse for createdBy
        public class CommentResponse
        {
            [JsonPropertyName("id")]
            public long Id { get; set; }

            [JsonPropertyName("postId")]
            public long PostId { get; set; }

            [JsonPropertyName("createdBy")]
            public UserResponse CreatedBy { get; set; } = null!;  // Updated to include UserResponse

            [JsonPropertyName("content")]
            public string Content { get; set; } = null!;

            [JsonPropertyName("createdAt")]
            public DateTime CreatedAt { get; set; }
        }

        // Response class to return comments and user data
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

            // Constructor for a single comment response
            public Response(int code, string message, string status, DateTime timestamp, CommentResponse commentResponse)
            {
                Code = code;
                Message = message;
                Status = status;
                Timestamp = timestamp;
                CommentResponse = commentResponse;
                CommentResponses = null;
            }

            // Constructor for a list of comment responses
            public Response(int code, string message, string status, DateTime timestamp, List<CommentResponse> commentResponses)
            {
                Code = code;
                Message = message;
                Status = status;
                Timestamp = timestamp;
                CommentResponses = commentResponses;
                CommentResponse = null;
            }

            // Constructor for a generic response without comment
            public Response(int code, string message, string status, DateTime timestamp)
            {
                Code = code;
                Message = message;
                Status = status;
                Timestamp = timestamp;
            }
        }
    }
}
