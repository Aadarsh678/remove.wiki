// import { Component, Input, Output, EventEmitter, OnInit, ChangeDetectionStrategy } from "@angular/core";
// import { CommonModule } from "@angular/common";
// import { ReactiveFormsModule, FormBuilder, FormGroup, Validators } from "@angular/forms";
// import { CommentService } from "../../../core/services";
// import { PostComment, User } from "../../../shared";
// import { MatButtonModule } from '@angular/material/button';
// import { MatIconModule } from '@angular/material/icon';
// import { ChangeDetectorRef } from '@angular/core';
// import { Auth } from "../../../core/services";

// @Component({
//   selector: "app-comments",
//   standalone: true,
//   imports: [CommonModule, ReactiveFormsModule, MatIconModule, MatButtonModule],
//   templateUrl: "./comments.html",
//   styleUrls: ["./comments.scss"],
//   changeDetection: ChangeDetectionStrategy.OnPush 
// })
// export class Comments implements OnInit {
//   @Input() postId!: number;
//   @Output() commentAdded = new EventEmitter<PostComment>();
//   @Output() commentUpdated = new EventEmitter<PostComment>();

//   addForm: FormGroup;
//   editForm: FormGroup;
//   comments: PostComment[] = [];
//   visibleComments: PostComment[] = [];
//   loading = false;
//   showAllComments = false;
//   user: User | null = null;

//   isEditMode: boolean = false;
//   editingComment: PostComment | null = null;

//   constructor(
//     private fb: FormBuilder,
//     private authService: Auth,
//     private commentService: CommentService,
//     private cdr: ChangeDetectorRef
//   ) {
//     this.addForm = this.fb.group({
//       content: ["", [Validators.required, Validators.minLength(5)]],
//     });

//     this.editForm = this.fb.group({
//       content: ["", [Validators.required, Validators.minLength(5)]],
//     });
//   }

//   ngOnInit(): void {
//     console.log("Component Initialized - ngOnInit");

//     // Load comments and user info
//     this.loadComments();
//     this.user = this.authService.getCurrentUser();
//     console.log("Current User Loaded:", this.user);
//   }

//   loadComments(): void {
//     console.log("Loading comments for postId:", this.postId);

//     this.commentService.getCommentsByPost(this.postId).subscribe({
//       next: (comments) => {
//         console.log("Comments loaded:", comments);
//         this.comments = comments;
//         this.comments = this.sortCommentsByDate(this.comments);
//         this.updateVisibleComments();
//       },
//       error: (err) => {
//         console.error("Error loading comments:", err);
//       },
//     });
//   }

//   sortCommentsByDate(comments: PostComment[]): PostComment[] {
//     console.log("Sorting comments by date:", comments);
//     return comments.sort((a, b) => {
//       const dateA = new Date(a.createdAt).getTime();
//       const dateB = new Date(b.createdAt).getTime();
//       return dateB - dateA; // For descending order (latest comment first)
//     });
//   }

//   onSubmitAddComment(): void {
//     console.log("Adding new comment:", this.addForm.value);
    
//     if (this.addForm.invalid || !this.postId) return;

//     this.loading = true;

//     this.commentService
//       .addComment({
//         content: this.addForm.value.content,
//         postId: this.postId,
//       })
//       .subscribe({
//         next: (comment) => {
//           console.log("New comment added:", comment);
//           // Add the new comment to the top of the array
//           this.comments.unshift(comment);

//           // Ensure comments are sorted correctly
//           this.comments = this.sortCommentsByDate(this.comments);

//           // Emit the newly added comment to parent
//           this.commentAdded.emit(comment);

//           // Reset the form and stop loading
//           this.addForm.reset();
//           this.loading = false;

//           // Update the visible comments based on the toggle
//           this.updateVisibleComments();

//           // Manually trigger change detection
//           this.cdr.detectChanges();
//           this.loadComments(); // Reload comments after adding
//         },
//         error: (err) => {
//           console.error("Error adding comment:", err);
//           this.loading = false;
//         },
//       });
//   }

//   onSubmitEditComment(): void {
//     console.log("Editing comment:", this.editingComment);

//     if (this.editForm.invalid || !this.editingComment) return;

//     this.loading = true;

//     const request = {
//       content: this.editForm.value.content,
//     };

//     this.commentService.updateComment(this.editingComment.id, request).subscribe({
//       next: (updatedComment) => {
//         console.log("Updated comment:", updatedComment);
//         const index = this.comments.findIndex((c) => c.id === updatedComment.id);
//         if (index > -1) {
//           this.comments[index] = updatedComment;
//           this.commentUpdated.emit(updatedComment);
//           this.cancelEdit();
//         }
//         this.loading = false;
//       },
//       error: (err) => {
//         console.error("Error updating comment:", err);
//         this.loading = false;
//       },
//     });
//   }

//   deleteComment(id: number): void {
//     console.log("Deleting comment with id:", id);

//     if (confirm("Are you sure you want to delete this comment?")) {
//       this.commentService.deleteComment(id).subscribe({
//         next: () => {
//           console.log("Deleted comment with id:", id);
//           this.comments = this.comments.filter((c) => c.id !== id);
//           this.updateVisibleComments();
//           this.loadComments();
//         },
//         error: (err) => {
//           console.error("Error deleting comment:", err);
//         },
//       });
//     }
//   }

//   updateVisibleComments(): void {
//     console.log("Updating visible comments - showAllComments:", this.showAllComments);
//     this.visibleComments = this.showAllComments ? this.comments : this.comments.slice(0, 2);
//   }

//   toggleComments(): void {
//     this.showAllComments = !this.showAllComments;
//     console.log("Toggled comment visibility - showAllComments:", this.showAllComments);
//     this.updateVisibleComments();
//   }

//   formatDate(date: string): string {
//     return new Date(date).toLocaleDateString();
//   }

//   editComment(comment: PostComment): void {
//     console.log("Editing comment:", comment);
//     this.isEditMode = true;
//     this.editingComment = comment;
//     this.editForm.setValue({ content: comment.content });
//   }

//   isCreator(comment: PostComment): boolean {
//     console.log("Checking if user is creator of comment:", comment);
//     return this.user?.id === comment.createdBy?.id;
//   }

//   cancelEdit(): void {
//     console.log("Canceling edit mode");
//     this.isEditMode = false;
//     this.editingComment = null;
//     this.editForm.reset();
//   }

//   getFieldError(fieldName: string): string | null {
//     const field = this.addForm.get(fieldName) || this.editForm.get(fieldName);
//     if (!field || !field.errors || !field.touched) return null;

//     if (field.errors["required"]) return `${fieldName.charAt(0).toUpperCase() + fieldName.slice(1)} is required`;
//     if (field.errors["minlength"])
//       return `${fieldName.charAt(0).toUpperCase() + fieldName.slice(1)} must be at least ${field.errors["minlength"].requiredLength} characters`;

//     return null;
//   }

//   isAdmin(): boolean {
//     console.log("Checking if user is admin");
//     return this.authService.isAdmin();
//   }
// }
import { Component, Input, Output, EventEmitter, OnInit, ChangeDetectionStrategy } from "@angular/core";
import { CommonModule } from "@angular/common";
import { ReactiveFormsModule, FormBuilder, FormGroup, Validators } from "@angular/forms";
import { CommentService } from "../../../core/services";
import { PostComment, User } from "../../../shared";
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
  changeDetection: ChangeDetectionStrategy.OnPush // Optional, for performance improvement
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

  isEditMode: boolean = false;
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
    console.log("Component Initialized - ngOnInit");

    // Load comments and user info
    this.loadComments();
    this.user = this.authService.getCurrentUser();
    console.log("Current User Loaded:", this.user);
  }

  loadComments(): void {
    console.log("Loading comments for postId:", this.postId);

    this.commentService.getCommentsByPost(this.postId).subscribe({
      next: (comments) => {
        console.log("Comments loaded:", comments);
        this.comments = comments;
        this.comments = this.sortCommentsByDate(this.comments);
        this.updateVisibleComments();
        // Manually trigger change detection after loading comments
        this.cdr.detectChanges();
      },
      error: (err) => {
        console.error("Error loading comments:", err);
      },
    });
  }

  sortCommentsByDate(comments: PostComment[]): PostComment[] {
    console.log("Sorting comments by date:", comments);
    return comments.sort((a, b) => {
      const dateA = new Date(a.createdAt).getTime();
      const dateB = new Date(b.createdAt).getTime();
      return dateB - dateA; // For descending order (latest comment first)
    });
  }

  onSubmitAddComment(): void {
    console.log("Adding new comment:", this.addForm.value);
    
    if (this.addForm.invalid || !this.postId) return;

    this.loading = true;

    this.commentService
      .addComment({
        content: this.addForm.value.content,
        postId: this.postId,
      })
      .subscribe({
        next: (comment) => {
          console.log("New comment added:", comment);
          // Add the new comment to the top of the array
          this.comments.unshift(comment);

          // Ensure comments are sorted correctly
          this.comments = this.sortCommentsByDate(this.comments);

          // Emit the newly added comment to parent
          this.commentAdded.emit(comment);

          // Reset the form and stop loading
          this.addForm.reset();
          this.loading = false;

          // Update the visible comments based on the toggle
          this.updateVisibleComments();

          // Manually trigger change detection after adding comment
          this.cdr.detectChanges();
        },
        error: (err) => {
          console.error("Error adding comment:", err);
          this.loading = false;
        },
      });
  }

  onSubmitEditComment(): void {
    console.log("Editing comment:", this.editingComment);

    if (this.editForm.invalid || !this.editingComment) return;

    this.loading = true;

    const request = {
      content: this.editForm.value.content,
    };

    this.commentService.updateComment(this.editingComment.id, request).subscribe({
      next: (updatedComment) => {
        console.log("Updated comment:", updatedComment);
        const index = this.comments.findIndex((c) => c.id === updatedComment.id);
        if (index > -1) {
          this.comments[index] = updatedComment;
          this.commentUpdated.emit(updatedComment);
          this.cancelEdit();
        }
        this.loading = false;

        // Manually trigger change detection after editing
        this.cdr.detectChanges();
      },
      error: (err) => {
        console.error("Error updating comment:", err);
        this.loading = false;
      },
    });
  }

  deleteComment(id: number): void {
    console.log("Deleting comment with id:", id);

    if (confirm("Are you sure you want to delete this comment?")) {
      this.commentService.deleteComment(id).subscribe({
        next: () => {
          console.log("Deleted comment with id:", id);
          this.comments = this.comments.filter((c) => c.id !== id);
          this.updateVisibleComments();

          // Manually trigger change detection after deleting
          this.cdr.detectChanges();
        },
        error: (err) => {
          console.error("Error deleting comment:", err);
        },
      });
    }
  }

  updateVisibleComments(): void {
    console.log("Updating visible comments - showAllComments:", this.showAllComments);
    this.visibleComments = this.showAllComments ? this.comments : this.comments.slice(0, 2);
  }

  toggleComments(): void {
    this.showAllComments = !this.showAllComments;
    console.log("Toggled comment visibility - showAllComments:", this.showAllComments);
    this.updateVisibleComments();
  }

  formatDate(date: string): string {
    return new Date(date).toLocaleDateString();
  }

  editComment(comment: PostComment): void {
    console.log("Editing comment:", comment);
    this.isEditMode = true;
    this.editingComment = comment;
    this.editForm.setValue({ content: comment.content });
  }

  isCreator(comment: PostComment): boolean {
    console.log("Checking if user is creator of comment:", comment);
    return this.user?.id === comment.createdBy?.id;
  }

  cancelEdit(): void {
    console.log("Canceling edit mode");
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
    console.log("Checking if user is admin");
    return this.authService.isAdmin();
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
            <span>{{ comment.createdBy && comment.createdBy.username || 'Unknown User' }}</span>

          </div>
        </div>

        <!-- COMMENT CONTENT -->
        <div *ngIf="!isEditMode || editingComment?.id !== comment.id" class="comment-content">
          {{ comment.content }}
        </div>

        <!-- EDIT MODE -->
        <div *ngIf="isEditMode && editingComment?.id === comment.id">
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

        <!-- COMMENT FOOTER -->
        <div class="comment-meta">
          <span class="comment-time">{{ formatDate(comment.createdAt) }}</span>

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
              (click)="deleteComment(comment.id)"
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
