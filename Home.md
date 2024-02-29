getSeloById(id: number): Observable<Selo | null> {
    let params = new HttpParams().set('seloId', id.toString());
    
    return this.http.get<Selo>(`${this.apiUrl}/GetById`, { params: params }).pipe(
      map(response => {
        // Supondo que a resposta seja o objeto Selo diretamente
        // Se a resposta for diferente, ajuste o mapeamento conforme necessário
        if (response && response.inSuccess) {
          return response.data; // Ajuste baseado na estrutura real da sua resposta
        }
        return null;
      }),
      catchError(() => {
        // Em caso de erro (incluindo 404 NotFound), retorna null
        return Observable.of(null);
      })
    );
  }

getSeloById(id: number): Observable<Selo | null> {
    return this.getSelos().pipe(
      map((selos: Selo[]) => selos.find(s => s.id === id) || null),
      catchError(() => of(null)) // Em caso de erro na requisição, retorna null
    );
  }