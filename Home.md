this is my old code for old dto
import { Injectable } from "@angular/core";
import { HttpClient } from "@angular/common/http";
import { BehaviorSubject, Observable } from "rxjs";
import { tap } from "rxjs/operators";
import { User, AuthResponse, UserRole } from "../../shared/models"; // Assuming UserRole is an enum

@Injectable({
  providedIn: "root",
})
export class Auth {
  private apiUrl = "http://localhost:7251/api/Auth";
  // private apiUrl = "http://localhost:8080/api/Auth";
  private currentUserSubject = new BehaviorSubject<User | null>(null);
  public currentUser$ = this.currentUserSubject.asObservable();

  constructor(private http: HttpClient) {
    this.loadStoredUser();
  }

  /** Load user from localStorage on init */
  private loadStoredUser(): void {
    const stored = localStorage.getItem("currentUser");
    if (stored) {
      const user = JSON.parse(stored) as User;
      this.currentUserSubject.next(user);
    }
  }

  /** Store basic auth credentials */
  private storeCredentials(email: string, password: string): void {
    const credentials = btoa(`${email}:${password}`);
    localStorage.setItem("basicAuth", credentials);
    localStorage.setItem("userEmail", email);
  }

  /** Clear stored credentials */
  private clearCredentials(): void {
    localStorage.removeItem("basicAuth");
    localStorage.removeItem("userEmail");
  }

  /** Register new user */
  register(username: string, email: string, password: string): Observable<AuthResponse> {
    return this.http.post<AuthResponse>(`${this.apiUrl}/register`, { username, email, password }).pipe(
      tap(response => this.setUserAfterAuth(response, email, password))
    );
  }

  /** Login user */
  login(email: string, password: string): Observable<AuthResponse> {
    return this.http.post<AuthResponse>(`${this.apiUrl}/login`, { email, password }).pipe(
      tap(response => this.setUserAfterAuth(response, email, password))
    );
  }

  /** Logout user */
  logout(): void {
    localStorage.removeItem("userId");
    localStorage.removeItem("currentUser");
    this.clearCredentials();
    this.currentUserSubject.next(null);
  }

  /** Set user after login/register */
  private setUserAfterAuth(user: AuthResponse, email: string, password: string): void {
    const normalizedUser = this.normalizeUserRole(user); // Normalize roles and handle email
    console.log("User after auth: ", user);
    localStorage.setItem("userId", user.id.toString());
    localStorage.setItem("currentUser", JSON.stringify(normalizedUser));
    this.storeCredentials(email, password);
    this.currentUserSubject.next(normalizedUser);
  }

  /** Normalize role from backend (Java or C#) */
  /** Normalize role from backend (Java or C#) */
/** Normalize role from backend (Java or C#) */
private normalizeUserRole(user: AuthResponse): User {
  // Ensure we handle undefined values by providing a default empty string if they are undefined
  const normalizedUser: User = {
    id: user.id,
    userName: user.userName ?? '',  // Default to empty string if undefined
    email: user.email ?? '',        // Default to empty string if undefined
    contact: user.contact ?? '',    // Default to empty string if undefined
    role: Array.isArray(user.roleNames) ? user.roleNames as UserRole[] : [user.role as UserRole], // Normalize roles
  };
  console.log("Normalized User: ", normalizedUser); // For debugging
  return normalizedUser;
}



  /** Get current user */
  getCurrentUser(): User | null {
    return this.currentUserSubject.value;
  }

  getCurrentUserId(): number | null {
    return this.currentUserSubject.value?.id || null;
  }

  /** Check if user is authenticated */
  isAuthenticated(): boolean {
    return !!this.currentUserSubject.value;
  }

  /** Check if user is admin (or superadmin) */
isAdmin(): boolean {
  const user = this.currentUserSubject.value;
  if (user?.role && Array.isArray(user.role)) {
    // Check if the array contains ADMIN or SUPERADMIN
    const isAdmin = user.role.includes(UserRole.ADMIN) || user.role.includes(UserRole.SUPERADMIN);
    return isAdmin;
  } else if (user?.role) {
    // If role is a single value (not array), check directly
    const isAdmin = user.role === UserRole.ADMIN || user.role === UserRole.SUPERADMIN;


    return isAdmin;
  }
  return false;
}

/** Check if user is superadmin */
isSuperAdmin(): boolean {
  const user = this.currentUserSubject.value;
  if (user?.role && Array.isArray(user.role)) {
    // Check if the array contains SUPERADMIN
    const isSuperAdmin = user.role.includes(UserRole.SUPERADMIN);

    return isSuperAdmin;
  } else if (user?.role) {
    // If role is a single value (not array), check directly
    const isSuperAdmin = user.role === UserRole.SUPERADMIN;
    return isSuperAdmin;
  }
  return false;
}

}
import { ReactiveFormsModule, FormBuilder, FormGroup, Validators } from "@angular/forms"
import { Router, RouterLink } from "@angular/router"
import { Auth } from "../../../core/services/auth"
import { CommonModule } from "@angular/common"
import { Component } from "@angular/core"

@Component({
  selector: "app-login",
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule,RouterLink],
  templateUrl: "./login.html",
  styleUrls: ["./login.scss"],
})
export class Login {
  form: FormGroup
  loading = false
  error: string | null = null

  constructor(
    private fb: FormBuilder,
    private authService: Auth,
    private router: Router,
  ) {
    this.form = this.fb.group({
      email: ["", [Validators.required, Validators.email]],
      password: ["", [Validators.required, Validators.minLength(6)]],
    })
  }

  onSubmit(): void {
    if (this.form.invalid) return

    this.loading = true
    this.error = null

    this.authService.login(this.form.value.email, this.form.value.password).subscribe({
      next: () => {
        if (this.authService.isAdmin()) {
      
        this.router.navigate(['/admin/dashboard']);
      } else {

        this.router.navigate(['/home']);
      }
      },
      error: (err) => {
        this.error = "Invalid email or password"
        this.loading = false
      },
    })
  }

  getFieldError(fieldName: string): string | null {
    const field = this.form.get(fieldName)
    if (!field || !field.errors || !field.touched) return null

    if (field.errors["required"]) return `${fieldName.charAt(0).toUpperCase() + fieldName.slice(1)} is required`
    if (field.errors["email"]) return "Invalid email format"
    if (field.errors["minlength"])
      return `${fieldName.charAt(0).toUpperCase() + fieldName.slice(1)} must be at least ${field.errors["minlength"].requiredLength} characters`

    return null
  }
}<div class="login-container">
  <div class="login-card">
    <h1>Login</h1>

    <form [formGroup]="form" (ngSubmit)="onSubmit()">
      <div class="form-group">
        <label for="email">Email</label>
        <input
          id="email"
          type="email"
          formControlName="email"
          placeholder="Enter your email"
          class="form-input"
        />
        <span class="error-text" *ngIf="getFieldError('email')">
          {{ getFieldError('email') }}
        </span>
      </div>

      <div class="form-group">
        <label for="password">Password</label>
        <input
          id="password"
          type="password"
          formControlName="password"
          placeholder="Enter your password"
          class="form-input"
        />
        <span class="error-text" *ngIf="getFieldError('password')">
          {{ getFieldError('password') }}
        </span>
      </div>

      <div *ngIf="error" class="error-message">
        {{ error }}
      </div>

      <button
        type="submit"
        [disabled]="form.invalid || loading"
        class="btn btn-primary"
      >
        {{ loading ? 'Logging in...' : 'Login' }}
      </button>
    </form>

    <p class="register-link">
      Don't have an account?
      <a routerLink="/auth/register">Register here</a>
    </p>
  </div>
</div>export enum UserRole {
  USER = "USER",
  ADMIN = "ADMIN",
  SUPERADMIN = "SUPERADMIN",
}

export interface User {
  id: number;
  userName: string;
  email: string;
  role: UserRole | UserRole[];  
  roles?: { name: string }[];
  contact: string;
}


export interface AuthResponse {
  id: number;
  userName: string;
  email: string;
  role: UserRole | string;  
  roleNames?: string[];     
  contact?: string;         
}


now this is my new dto dotnet
using System.Text.Json.Serialization;

namespace IssueManagementSystem.Application.DTOs
{
    public class AuthDtos
    {
        // Register Request DTO
        public class RegisterRequestDto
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
        public class RegisterResponseDto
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
        public class LoginRequestDto
        {
            [JsonPropertyName("email")]
            public string Email { get; set; } = null!;

            [JsonPropertyName("password")]
            public string Password { get; set; } = null!;
        }

        // Login Response DTO
        public class LoginResponseDto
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
        public class ChangeUserRoleRequestDto
        {
            [JsonPropertyName("id")]
            public int id { get; set; }
        }

        // Promote/Demote Response
        public class PromoteResponseDto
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
        public class UserListResponseDto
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
}
modify my old code for this dto
user role can be single enum or array
because single enum is for dotnet backend and array is for java
adjust accordingly