REST должен использоваться только в случае крайней необходимости (например, требование заказчика). При этом обязательно надо рассмотреть возможность написания GraphQL-прослойки над REST.

## Обработка ошибок

Необходимо конвертировать известные ошибки сети в GraphQL-ошибки.

```typescript
/** Converts given network errors to GraphQL errors */
    private static getErrorConverterLink(networkErrorList: NetworkError[]) {
        return new ApolloLink((operation, forward) => {
            return new Observable<FetchResult>(observer => {
                let sub: ZenObservable.Subscription;

                try {
                    sub = forward!(operation).subscribe({
                        next(result) {
                            observer.next(result);
                        },
                        error(networkError) {
                            if (isNetworkErrorKnown(networkError, networkErrorList)) {
                                const processableError = networkError as ProcessableError;
                                observer.next({
                                    errors: [
                                        new GraphQLError(
                                            processableError.result.message || 'Unknown network error',
                                            undefined,
                                            undefined,
                                            undefined,
                                            undefined,
                                            networkError,
                                            { code: processableError.result.code },
                                        ),
                                    ],
                                });
                            }
                            observer.error(networkError);
                        },
                        complete: observer.complete.bind(observer),
                    });
                } catch (e) {
                    observer.error(e);
                }

                return () => {
                    if (sub) sub.unsubscribe();
                };
            });
        });
    }
```