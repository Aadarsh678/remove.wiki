import { Injectable } from '@angular/core';
import {
  HttpEvent,
  HttpHandler,
  HttpInterceptor,
  HttpRequest,
  HttpResponse,
  HttpErrorResponse
} from '@angular/common/http';
import { Observable, map, catchError, throwError } from 'rxjs';

@Injectable()
export class JavaResponseInterceptor implements HttpInterceptor {

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {

    return next.handle(req).pipe(

      // ---- SUCCESS RESPONSE TRANSFORMATION ----
      map(event => {
        if (event instanceof HttpResponse) {

          const body = event.body;

          // Check Java API format
          const isJava =
            body &&
            body.code !== undefined &&
            body.status !== undefined &&
            body.message !== undefined;

          if (isJava) {
            return event.clone({
              body: body.data ?? body   // unwrap data
            });
          }
        }

        return event;
      }),

      // ---- ERROR HANDLING ----
      catchError((error: HttpErrorResponse) => {
        
        let javaErr = error.error;

        const isJavaError =
          javaErr &&
          javaErr.code !== undefined &&
          javaErr.status !== undefined &&
          javaErr.message !== undefined;

        if (isJavaError) {

          const normalizedError = {
            code: javaErr.code,
            message: javaErr.message,
            status: javaErr.status,
            timestamp: javaErr.timestamp,
            data: javaErr.data
          };

          return throwError(() => normalizedError);
        }

        return throwError(() => error);
      })
    );
  }
}
