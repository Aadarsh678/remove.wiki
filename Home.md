import { Component, Input, Output, EventEmitter, OnInit, ChangeDetectorRef } from "@angular/core";
import { CommonModule } from "@angular/common";
import { ReactiveFormsModule, FormBuilder, FormGroup, Validators } from "@angular/forms";
import { CommentService, Auth } from "../../../core/services";
import { CommentApiResponse, PostComment, CommentResponse, CommentUser, CreateCommentRequest, UpdateCommentRequest } from "../../../shared";
import { MatButtonModule } from "@angular/material/button";
import { MatIconModule } from "@angular/material/icon";

@Component({
  selector: "app-comments",
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule, MatButtonModule, MatIconModule],
  templateUrl: "./comments.html",
  styleUrls: ["./comments.scss"]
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

  user: CommentUser | null = null;
  isEditMode = false;
  editingComment: PostComment | null = null;

  constructor(
    private fb: FormBuilder,
    private authService: Auth,
    private commentService: CommentService,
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
    this.loadComments();
    this.user = this.authService.getCurrentUser();
  }

  loadComments(): void {
    this.commentService.getCommentsByPost(this.postId).subscribe({
      next: (response: CommentApiResponse) => {
        const rawComments = response.commentResponses || (response.commentResponse ? [response.commentResponse] : []);
        this.comments = this.sortCommentsByDate(rawComments);
        this.updateVisibleComments();
      },
      error: (err) => console.error("Error loading comments:", err)
    });
  }

  sortCommentsByDate(comments: CommentResponse[]): PostComment[] {
    return comments
      .map(c => ({ ...c })) // map to PostComment if needed
      .sort((a, b) => new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime());
  }

  onSubmitAddComment(): void {
    if (this.addForm.invalid || !this.postId) return;

    const request: CreateCommentRequest = {
      postId: this.postId,
      content: this.addForm.value.content
    };

    this.loading = true;
    this.commentService.addComment(request).subscribe({
      next: (comment: PostComment) => {
        this.comments.unshift(comment);
        this.comments = this.sortCommentsByDate(this.comments);
        this.commentAdded.emit(comment);
        this.addForm.reset();
        this.loading = false;
        this.updateVisibleComments();
        this.cdr.markForCheck();
      },
      error: (err) => {
        console.error("Error adding comment:", err);
        this.loading = false;
      }
    });
  }

  onSubmitEditComment(): void {
    if (!this.editingComment || this.editForm.invalid) return;

    const request: UpdateCommentRequest = { content: this.editForm.value.content };
    this.loading = true;

    this.commentService.updateComment(this.editingComment.id, request).subscribe({
      next: (updated: PostComment) => {
        const idx = this.comments.findIndex(c => c.id === updated.id);
        if (idx > -1) this.comments[idx] = updated;
        this.commentUpdated.emit(updated);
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

  updateVisibleComments(): void {
    this.visibleComments = this.showAllComments ? this.comments : this.comments.slice(0, 2);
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

  isCreator(comment: PostComment): boolean {
    return !!(this.user && comment.createdBy.id === this.user.id);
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
}
