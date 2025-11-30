No overload matches this call.
  Overload 1 of 2, '(observerOrNext?: Partial<Observer<PostComment[]>> | ((value: PostComment[]) => void) | undefined): Subscription', gave the following error.
    Type '(data: CommentApiResponse) => void' is not assignable to type '(value: PostComment[]) => void'.
      Types of parameters 'data' and 'value' are incompatible.
        Type 'PostComment[]' is missing the following properties from type 'CommentApiResponse': code, message, status, timestamp
  Overload 2 of 2, '(next?: ((value: PostComment[]) => void) | null | undefined, error?: ((error: any) => void) | null | undefined, complete?: (() => void) | null | undefined): Subscription', gave the following error.
    Object literal may only specify known properties, and 'next' does not exist in type '(value: PostComment[]) => void'.