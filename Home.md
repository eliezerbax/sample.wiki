getSeloById(id: number): Observable<Selo | null> {
    let params = new HttpParams().set('seloId', id.toString());

    return this.http.get<SeloResponse>(`${this.apiUrl}/GetById`, { params: params }).pipe(
      map(response => {
        // Certifique-se de que 'response.data' é do tipo Selo ou ajuste conforme necessário
        if (response && response.inSuccess) {
          // Assumindo que 'response.data' é um único objeto Selo ou null
          return response.data;
        }
        return null;
      }),
      catchError(() => {
        // Corrigido para retornar um Observable que emite 'null'
        return of(null);
      })
    );
  }