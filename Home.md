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


import { Component, Input, Output, EventEmitter, OnInit, ChangeDetectionStrategy, ChangeDetectorRef } from "@angular/core";
import { CommonModule } from "@angular/common";
import { ReactiveFormsModule, FormBuilder, FormGroup, Validators } from "@angular/forms";
import { CommentService, Auth } from "../../../core/services";
import { PostComment, User } from "../../../shared";
import { MatButtonModule } from '@angular/material/button';
import { MatIconModule } from '@angular/material/icon';

@Component({
  selector: "app-comments",
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule, MatIconModule, MatButtonModule],
  templateUrl: "./comments.html",
  styleUrls: ["./comments.scss"],
  changeDetection: ChangeDetectionStrategy.Default // default CD works without manual triggers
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
    private commentService: CommentService,
    private authService: Auth,
    private cdr: ChangeDetectorRef
  ) {
    this.addForm = this.fb.group({
      content: ["", [Validators.required, Validators.minLength(5)]]
    });

    this.editForm = this.fb.group({
      content: ["", [Validators.required, Validators.minLength(5)]]
    });
  }

  ngOnInit(): void {
    this.user = this.authService.getCurrentUser();
    this.loadComments();
  }

  loadComments(): void {
    if (!this.postId) return;

    this.commentService.getCommentsByPost(this.postId).subscribe({
      next: (data) => {
        this.comments = Array.isArray(data) ? data : [];
        this.comments = this.sortCommentsByDate(this.comments);
        this.updateVisibleComments();
      },
      error: (err) => console.error("Error loading comments:", err)
    });
  }

  sortCommentsByDate(comments: PostComment[]): PostComment[] {
    return comments.sort((a, b) => new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime());
  }

  onSubmitAddComment(): void {
    if (!this.postId || this.addForm.invalid) return;

    this.loading = true;

    this.commentService.addComment({ content: this.addForm.value.content, postId: this.postId }).subscribe({
      next: (comment) => {
        this.comments = [comment, ...this.comments]; // create new array to ensure immutability
        this.commentAdded.emit(comment);
        this.addForm.reset();
        this.loading = false;
        this.updateVisibleComments();
        this.loadComments();
      },
      error: (err) => {
        console.error("Error adding comment:", err);
        this.loading = false;
      }
    });
  }

  onSubmitEditComment(): void {
    if (!this.editingComment || this.editForm.invalid) return;

    this.loading = true;
    const content = this.editForm.value.content;

    this.commentService.updateComment(this.editingComment.id, { content }).subscribe({
      next: (updatedComment) => {
        this.comments = this.comments.map(c => c.id === updatedComment.id ? updatedComment : c);
        this.commentUpdated.emit(updatedComment);
        this.cancelEdit();
        this.loading = false;
        this.updateVisibleComments();
        this.updateVisibleComments();
      },
      error: (err) => {
        console.error("Error updating comment:", err);
        this.loading = false;
      }
    });
  }

  deleteComment(id: number): void {
    if (!confirm("Are you sure you want to delete this comment?")) return;

    this.commentService.deleteComment(id).subscribe({
      next: () => {
        this.comments = this.comments.filter(c => c.id !== id);
        this.updateVisibleComments();
      },
      error: (err) => console.error("Error deleting comment:", err)
    });
  }

  toggleComments(): void {
    this.showAllComments = !this.showAllComments;
    this.updateVisibleComments();
  }

  updateVisibleComments(): void {
    this.visibleComments = this.showAllComments ? this.comments : this.comments.slice(0, 2);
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

  isCreator(comment: PostComment): boolean {
    return this.user?.id === comment.createdBy?.id;
  }

  isAdmin(): boolean {
    return this.authService.isAdmin();
  }

  getFieldError(fieldName: string): string | null {
    const field = this.addForm.get(fieldName) || this.editForm.get(fieldName);
    if (!field || !field.errors || !field.touched) return null;

    if (field.errors["required"]) return `${fieldName} is required`;
    if (field.errors["minlength"]) return `${fieldName} must be at least ${field.errors["minlength"].requiredLength} characters`;
    return null;
  }

  formatDate(date: string): string {
    return new Date(date).toLocaleDateString();
  }
}
