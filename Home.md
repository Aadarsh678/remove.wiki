// Represents the user who created the comment (matches .NET UserResponse DTO)
export interface CommentUser {
  id: number;
  username: string;
  email: string;
  contact: string;
}

// Represents a single comment returned from backend (.NET CommentResponse)
export interface CommentResponse {
  id: number;
  postId: number;
  createdBy: CommentUser;
  content: string;
  createdAt: Date; // Converted to Date in interceptor
}

// Request to create a new comment (matches .NET CreateCommentRequest)
export interface CreateCommentRequest {
  postId: number;
  content: string;
}

// Request to update a comment (matches .NET UpdateCommentRequest)
export interface UpdateCommentRequest {
  content: string;
}

// Full API response wrapper (matches .NET Response class)
export interface CommentApiResponse {
  code: number;
  message: string;
  status: string;
  timestamp: Date;

  commentResponse?: CommentResponse | null;
  commentResponses?: CommentResponse[] | null;
}
import { Component, Input, Output, EventEmitter, OnInit } from "@angular/core";
import { CommonModule } from "@angular/common";
import { ReactiveFormsModule, FormBuilder, FormGroup, Validators } from "@angular/forms";
import { CommentService } from "../../../core/services";
import { CommentApiResponse, CommentResponse, PostComment, CommentUser, User } from "../../../shared";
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

  addForm: FormGroup;
  editForm: FormGroup;

  comments: PostComment[] = [];
  visibleComments: PostComment[] = [];

  loading = false;
  showAllComments = false;

  user: User | null = null;

  isEditMode = false;
  editingComment: PostComment | null = null;

  constructor(
    private fb: FormBuilder,
    private authService: Auth,
    private commentService: CommentService,
    private cdr: ChangeDetectorRef
  ) {
    this.addForm = this.fb.group({
      content: ["", [Validators.required, Validators.minLength(5)]],
    });

    this.editForm = this.fb.group({
      content: ["", [Validators.required, Validators.minLength(5)]],
    });
  }

  ngOnInit(): void {
    this.loadComments();
    this.user = this.authService.getCurrentUser();
  }

  // ------------------------
  // LOAD COMMENTS
  // ------------------------
  loadComments(): void {
    this.commentService.getCommentsByPost(this.postId).subscribe({
      next: (data: CommentApiResponse) => {
        const rawComments: CommentResponse[] =
          data.commentResponses ||
          (data.commentResponse ? [data.commentResponse] : []);

        // Convert CommentResponse → PostComment
        this.comments = rawComments.map(c => this.mapComment(c));

        this.comments = this.sortCommentsByDate(this.comments);
        this.updateVisibleComments();
      },
      error: (err) => console.error("Error loading comments:", err),
    });
  }

  // ------------------------
  // MAPPING .NET RESPONSE → ANGULAR INTERFACE
  // ------------------------
  mapComment(dto: CommentResponse): PostComment {
    return {
      id: dto.id,
      postId: dto.postId,
      content: dto.content,
      createdAt: new Date(dto.createdAt),
      createdBy: {
        id: dto.createdBy.id,
        username: dto.createdBy.username,
        email: dto.createdBy.email,
        contact: dto.createdBy.contact
      }
    };
  }

  // ------------------------
  // SORT COMMENTS
  // ------------------------
  sortCommentsByDate(comments: PostComment[]): PostComment[] {
    return comments.sort((a, b) => {
      return new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime();
    });
  }

  // ------------------------
  // ADD COMMENT
  // ------------------------
  onSubmitAddComment(): void {
    if (this.addForm.invalid || !this.postId) return;

    this.loading = true;

    this.commentService
      .addComment({
        content: this.addForm.value.content,
        postId: this.postId,
      })
      .subscribe({
        next: (dto: CommentResponse) => {
          const newComment = this.mapComment(dto);

          this.comments.unshift(newComment);
          this.comments = this.sortCommentsByDate(this.comments);

          this.commentAdded.emit(newComment);

          this.addForm.reset();
          this.loading = false;

          this.updateVisibleComments();
          this.cdr.markForCheck();
        },
        error: (err) => {
          console.error("Error adding comment:", err);
          this.loading = false;
        },
      });
  }

  // ------------------------
  // EDIT COMMENT
  // ------------------------
  onSubmitEditComment(): void {
    if (this.editForm.invalid || !this.editingComment) return;

    this.loading = true;

    this.commentService
      .updateComment(this.editingComment.id, { content: this.editForm.value.content })
      .subscribe({
        next: (dto: CommentResponse) => {
          const updated = this.mapComment(dto);

          const idx = this.comments.findIndex(c => c.id === updated.id);
          if (idx > -1) {
            this.comments[idx] = updated;
            this.commentUpdated.emit(updated);
          }

          this.cancelEdit();
          this.loadComments();
          this.loading = false;
        },
        error: (err) => {
          console.error("Error updating comment:", err);
          this.loading = false;
        },
      });
  }

  // ------------------------
  // DELETE COMMENT
  // ------------------------
  deleteComment(id: number): void {
    if (confirm("Are you sure you want to delete this comment?")) {
      this.commentService.deleteComment(id).subscribe({
        next: () => {
          this.comments = this.comments.filter(c => c.id !== id);
          this.updateVisibleComments();
        },
        error: (err) => console.error("Error deleting comment:", err),
      });
    }
  }

  // ------------------------
  // UI HELPERS
  // ------------------------
  updateVisibleComments(): void {
    this.visibleComments = this.showAllComments
      ? this.comments
      : this.comments.slice(0, 2);
  }

  toggleComments(): void {
    this.showAllComments = !this.showAllComments;
    this.updateVisibleComments();
  }

  editComment(comment: PostComment): void {
    this.isEditMode = true;
    this.editingComment = comment;
    this.editForm.setValue({ content: comment.content });
  }

  cancelEdit(): void {
    this.isEditMode = false;
    this.editingComment = null;
    this.editForm.reset();
  }

  isCreator(c: PostComment): boolean {
    return !!(this.user && c.createdBy.id === this.user.id);
  }

  isAdmin(): boolean {
    return this.authService.isAdmin();
  }

  getFieldError(fieldName: string): string | null {
    const field = this.addForm.get(fieldName) || this.editForm.get(fieldName);
    if (!field || !field.errors || !field.touched) return null;

    if (field.errors["required"]) return `${fieldName} is required`;
    if (field.errors["minlength"])
      return `${fieldName} must be at least ${field.errors["minlength"].requiredLength} characters`;

    return null;
  }
}

<div class="comments-container">

  <!-- ADD COMMENT FORM -->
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

  <!-- COMMENTS LIST -->
  <div class="comments-list">
    <div *ngIf="comments.length > 0">

      <div *ngFor="let comment of visibleComments" class="comment-item">

        <!-- COMMENT HEADER -->
        <div class="comment-header">
          <mat-icon>account_circle</mat-icon>

          <div class="comment-author">
            <span>{{ comment.createdBy?.username || 'Unknown User' }}</span>
          </div>
        </div>

        <!-- COMMENT CONTENT -->
        <div *ngIf="!isEditMode || editingComment?.commentId !== comment.commentId"
             class="comment-content">
          {{ comment.content }}
        </div>

        <!-- EDIT MODE -->
        <div *ngIf="isEditMode && editingComment?.commentId === comment.commentId">
          <form [formGroup]="editForm" (ngSubmit)="onSubmitEditComment()">

            <textarea
              formControlName="content"
              rows="1"
              class="form-input"
              placeholder="Edit your comment..."
            ></textarea>

            <span class="error-text" *ngIf="getFieldError('content')">
              {{ getFieldError('content') }}
            </span>

            <button type="submit" class="btn btn-primary" [disabled]="editForm.invalid || loading">
              {{ loading ? 'Updating...' : 'Update' }}
            </button>

            <button type="button" class="btn btn-secondary" (click)="cancelEdit()">
              Cancel
            </button>
          </form>
        </div>

        <!-- FOOTER -->
        <div class="comment-meta">
          <span class="comment-time">{{ comment.createdAt }}</span>

          <div class="comment-actions">

            <!-- EDIT BUTTON -->
            <button
              *ngIf="!isEditMode && isCreator(comment)"
              (click)="editComment(comment)"
              class="btn-edit"
            >
              <mat-icon>edit</mat-icon>
            </button>

            <!-- DELETE BUTTON -->
            <button
              *ngIf="isCreator(comment) || isAdmin()"
              (click)="deleteComment(comment.commentId)"
              class="btn-delete"
            >
              <mat-icon>delete</mat-icon>
            </button>

          </div>
        </div>

      </div>

      <!-- SEE MORE / SEE LESS BUTTON -->
      <button *ngIf="comments.length > 2" (click)="toggleComments()" class="see-more-btn">
        {{ showAllComments ? 'See less comments' : 'See more comments' }}
      </button>

    </div>

    <!-- NO COMMENTS -->
    <p *ngIf="comments.length === 0" class="no-comments">
      No comments yet. Be the first to comment!
    </p>
  </div>
</div>
