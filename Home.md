import { Component, Input, Output, EventEmitter, OnInit, ChangeDetectionStrategy, ChangeDetectorRef } from "@angular/core";
import { CommonModule } from "@angular/common";
import { ReactiveFormsModule, FormBuilder, FormGroup, Validators } from "@angular/forms";
import { CommentService } from "../../../core/services";
import { PostComment, User } from "../../../shared";
import { MatButtonModule } from '@angular/material/button';
import { MatIconModule } from '@angular/material/icon';
import { Auth } from "../../../core/services";

@Component({
  selector: "app-comments",
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule, MatIconModule, MatButtonModule],
  templateUrl: "./comments.html",
  styleUrls: ["./comments.scss"],
  changeDetection: ChangeDetectionStrategy.OnPush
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
    this.user = this.authService.getCurrentUser();
    this.loadComments();
  }

  loadComments(): void {
    this.commentService.getCommentsByPost(this.postId).subscribe({
      next: (comments) => {
        this.comments = this.sortCommentsByDate(comments);
        this.updateVisibleComments();
        this.cdr.detectChanges();
      },
      error: (err) => console.error("Error loading comments:", err)
    });
  }

  sortCommentsByDate(comments: PostComment[]): PostComment[] {
    return comments.sort((a, b) => new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime());
  }

  onSubmitAddComment(): void {
    if (this.addForm.invalid || !this.postId) return;

    this.loading = true;

    this.commentService.addComment({
      content: this.addForm.value.content,
      postId: this.postId
    }).subscribe({
      next: (comment) => {
        // Create new array reference for OnPush detection
        this.comments = [comment, ...this.comments];
        this.comments = this.sortCommentsByDate(this.comments);
        this.updateVisibleComments();
        this.commentAdded.emit(comment);

        this.addForm.reset();
        this.loading = false;
        this.cdr.detectChanges();
      },
      error: (err) => {
        console.error("Error adding comment:", err);
        this.loading = false;
      }
    });
  }

  onSubmitEditComment(): void {
    if (this.editForm.invalid || !this.editingComment) return;

    this.loading = true;
    const request = { content: this.editForm.value.content };

    this.commentService.updateComment(this.editingComment.id, request).subscribe({
      next: (updatedComment) => {
        const index = this.comments.findIndex(c => c.id === updatedComment.id);
        if (index > -1) {
          const updated = [...this.comments];
          updated[index] = updatedComment;
          this.comments = updated;
          this.updateVisibleComments();
          this.commentUpdated.emit(updatedComment);
          this.cancelEdit();
        }
        this.loading = false;
        this.cdr.detectChanges();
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
        this.cdr.detectChanges();
      },
      error: (err) => console.error("Error deleting comment:", err)
    });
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

  editComment(comment: PostComment): void {
    this.isEditMode = true;
    this.editingComment = comment;
    this.editForm.setValue({ content: comment.content });
  }

  isCreator(comment: PostComment): boolean {
    return this.user?.id === comment.createdBy?.id;
  }

  cancelEdit(): void {
    this.isEditMode = false;
    this.editingComment = null;
    this.editForm.reset();
  }

  getFieldError(fieldName: string): string | null {
    const field = this.addForm.get(fieldName) || this.editForm.get(fieldName);
    if (!field || !field.errors || !field.touched) return null;
    if (field.errors["required"]) return `${fieldName.charAt(0).toUpperCase() + fieldName.slice(1)} is required`;
    if (field.errors["minlength"]) return `${fieldName.charAt(0).toUpperCase() + fieldName.slice(1)} must be at least ${field.errors["minlength"].requiredLength} characters`;
    return null;
  }

  isAdmin(): boolean {
    return this.authService.isAdmin();
  }
}
