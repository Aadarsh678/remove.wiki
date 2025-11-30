import { Injectable } from "@angular/core";
import { HttpClient } from "@angular/common/http";
import { BehaviorSubject, Observable } from "rxjs";
import { tap } from "rxjs/operators";
import { User, AuthResponse, UserRole } from "../../shared/models";

@Injectable({
  providedIn: "root",
})
export class Auth {
  private apiUrl = "http://localhost:7251/api/Auth";
  private currentUserSubject = new BehaviorSubject<User | null>(null);
  public currentUser$ = this.currentUserSubject.asObservable();

  constructor(private http: HttpClient) {
    this.loadStoredUser();
  }

  private loadStoredUser(): void {
    const stored = localStorage.getItem("currentUser");
    if (stored) {
      const user = JSON.parse(stored) as User;
      this.currentUserSubject.next(user);
    }
  }

  private storeCredentials(email: string, password: string): void {
    const credentials = btoa(`${email}:${password}`);
    localStorage.setItem("basicAuth", credentials);
    localStorage.setItem("userEmail", email);
  }

  private clearCredentials(): void {
    localStorage.removeItem("basicAuth");
    localStorage.removeItem("userEmail");
  }

  register(username: string, email: string, password: string, contact: string): Observable<AuthResponse> {
    return this.http.post<AuthResponse>(`${this.apiUrl}/register`, { username, email, password, contact }).pipe(
      tap(response => this.setUserAfterAuth(response, email, password))
    );
  }

  login(email: string, password: string): Observable<AuthResponse> {
    return this.http.post<AuthResponse>(`${this.apiUrl}/login`, { email, password }).pipe(
      tap(response => this.setUserAfterAuth(response, email, password))
    );
  }

  logout(): void {
    localStorage.removeItem("userId");
    localStorage.removeItem("currentUser");
    this.clearCredentials();
    this.currentUserSubject.next(null);
  }

  private setUserAfterAuth(user: AuthResponse, email: string, password: string): void {
    const normalizedUser = this.normalizeUserRole(user);
    localStorage.setItem("userId", user.id.toString());
    localStorage.setItem("currentUser", JSON.stringify(normalizedUser));
    this.storeCredentials(email, password);
    this.currentUserSubject.next(normalizedUser);
  }

  /** Normalize role from backend (Java or .NET) */
  private normalizeUserRole(user: AuthResponse): User {
    const roles: UserRole[] = [];

    if (user.roleNames && Array.isArray(user.roleNames)) {
      // Dotnet backend
      roles.push(...user.roleNames.map(r => r as UserRole));
    } else if (user.role) {
      // Java backend
      roles.push(user.role as UserRole);
    }

    const normalizedUser: User = {
      id: user.id,
      userName: user.userName ?? "",
      email: user.email ?? "",
      contact: user.contact ?? "",
      role: roles.length === 1 ? roles[0] : roles, // single enum if only 1 role
    };

    console.log("Normalized User:", normalizedUser);
    return normalizedUser;
  }

  getCurrentUser(): User | null {
    return this.currentUserSubject.value;
  }

  getCurrentUserId(): number | null {
    return this.currentUserSubject.value?.id || null;
  }

  isAuthenticated(): boolean {
    return !!this.currentUserSubject.value;
  }

  isAdmin(): boolean {
    const user = this.currentUserSubject.value;
    if (!user) return false;

    if (Array.isArray(user.role)) {
      return user.role.includes(UserRole.ADMIN) || user.role.includes(UserRole.SUPERADMIN);
    }
    return user.role === UserRole.ADMIN || user.role === UserRole.SUPERADMIN;
  }

  isSuperAdmin(): boolean {
    const user = this.currentUserSubject.value;
    if (!user) return false;

    if (Array.isArray(user.role)) {
      return user.role.includes(UserRole.SUPERADMIN);
    }
    return user.role === UserRole.SUPERADMIN;
  }
}




export enum UserRole {
  USER = "USER",
  ADMIN = "ADMIN",
  SUPERADMIN = "SUPERADMIN",
}

export interface User {
  id: number;
  userName: string;
  email: string;
  role: UserRole | UserRole[]; // single enum (dotnet) or array (java)
  contact: string;
}

export interface AuthResponse {
  id: number;
  userName: string;
  email: string;
  role?: UserRole | string;      // Java backend might use this
  roleNames?: string[];           // Dotnet backend uses this
  contact?: string;
}
