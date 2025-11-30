import {
  HttpEvent,
  HttpHandler,
  HttpInterceptor,
  HttpRequest,
  HttpResponse,
  HttpErrorResponse
} from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable, map, catchError, throwError } from 'rxjs';

@Injectable()
export class JavaBackendNormalizerInterceptor implements HttpInterceptor {

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {

    // You can also detect based on environment:
    // if (environment.backend !== 'java') return next.handle(req);

    return next.handle(req).pipe(

      map(event => {
        if (event instanceof HttpResponse) {

          const body = event.body;

          // If Java response contains 'code' AND 'status', it is Java format → normalize
          if (body && typeof body === 'object' && "code" in body && "status" in body) {
            return event.clone({ body: this.normalizeJavaSuccess(body) });
          }

          return event;
        }

        return event;
      }),

      catchError((error: HttpErrorResponse) => {

        // Java error also comes inside a JSON with code/message/status
        if (error.error && error.error.code && error.error.status) {
          const normalized = this.normalizeJavaError(error.error);

          return throwError(() => new HttpErrorResponse({
            status: error.status,
            error: normalized
          }));
        }

        return throwError(() => error);
      })
    );
  }

  // -------------------------------
  // 🔷 SUCCESS NORMALIZATION
  // -------------------------------
  private normalizeJavaSuccess(java: any) {

    /**
     * JAVA SUCCESS FORMAT EXAMPLES:
     * For Register:
     * { code, status, message, timestamp, data: { id, userName, email, roleNames[], contact } }
     *
     * For PostResponse:
     * { code, status, message, data: PostResponse }
     *
     * For Comment:
     * uses commentResponse or commentResponses
     */

    // When Java wraps actual object inside .data, extract that
    if (java.data) return java.data;

    // Comment system:
    if (java.commentResponse) return java.commentResponse;
    if (java.commentResponses) return java.commentResponses;

    // Other special cases:
    if (java.postResponse) return java.postResponse;
    if (java.userResponse) return java.userResponse;
    if (java.data === null) return null;

    // If nothing matches, return raw Java response
    return java;
  }

  // -------------------------------
  // 🔴 ERROR NORMALIZATION
  // -------------------------------
  private normalizeJavaError(javaErr: any) {

    /**
     * JAVA ERROR FORMAT:
     * {
     *    code: 409,
     *    status: "Conflict",
     *    message: "Email already exists",
     *    timestamp: "...",
     *    errors?: [ ... ]
     * }
     *
     * .NET EXPECTS:
     * {
     *   code,
     *   message,
     *   status,
     *   timestamp,
     *   data: errors or null
     * }
     */

    return {
      code: javaErr.code ?? 500,
      message: javaErr.message ?? "Unknown error",
      status: javaErr.status ?? "Error",
      timestamp: javaErr.timestamp ?? new Date().toISOString(),
      data: javaErr.errors ?? null
    };
  }
}
