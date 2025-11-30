import { Component, Input, Output, EventEmitter, OnInit, ChangeDetectionStrategy } from "@angular/core";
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
  changeDetection: ChangeDetectionStrategy.Default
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
    private authService: Auth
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
        this.comments = Array.isArray(data) ? this.sortCommentsByDate(data) : [];
        this.updateVisibleComments();
      },
      error: (err) => console.error("Error loading comments:", err)
    });
  }

  private sortCommentsByDate(comments: PostComment[]): PostComment[] {
    return comments.sort((a, b) => new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime());
  }

  // ADD COMMENT
  onSubmitAddComment(): void {
    if (!this.postId || this.addForm.invalid) return;

    this.loading = true;
    const newComment = { content: this.addForm.value.content, postId: this.postId };

    this.commentService.addComment(newComment).subscribe({
      next: (comment) => {
        // Immutable update: create new array
        this.comments = [comment, ...this.comments];
        this.commentAdded.emit(comment);
        this.addForm.reset();
        this.loading = false;
        this.updateVisibleComments();
      },
      error: (err) => {
        console.error("Error adding comment:", err);
        this.loading = false;
      }
    });
  }

  // EDIT COMMENT
  onSubmitEditComment(): void {
    if (!this.editingComment || this.editForm.invalid) return;

    this.loading = true;
    const content = this.editForm.value.content;

    this.commentService.updateComment(this.editingComment.id, { content }).subscribe({
      next: (updatedComment) => {
        // Immutable update: replace the updated comment in a new array
        this.comments = this.comments.map(c => c.id === updatedComment.id ? updatedComment : c);
        this.commentUpdated.emit(updatedComment);
        this.cancelEdit();
        this.loading = false;
        this.updateVisibleComments();
      },
      error: (err) => {
        console.error("Error updating comment:", err);
        this.loading = false;
      }
    });
  }

  // DELETE COMMENT
  deleteComment(id: number): void {
    if (!confirm("Are you sure you want to delete this comment?")) return;

    this.commentService.deleteComment(id).subscribe({
      next: () => {
        // Immutable update: remove comment in a new array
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

  private updateVisibleComments(): void {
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
