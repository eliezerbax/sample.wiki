getSeloById(id: number): Observable<Selo | null> { 
    let params = new HttpParams().set('seloId', id.toString());

  return this.http.get<SeloResponse>(`${this.apiUrl}/GetById`, { params: params }).pipe(
    map(response => {
      
      if (response && response.inSuccess) {
        return response.data; 
      }
      return null;
    }),
    catchError(() => {
     
       return null;
    })
  );
  }

getSeloById(id: number): Observable<Selo | null> {
    return this.getSelos().pipe(
      map((selos: Selo[]) => selos.find(s => s.id === id) || null),
      catchError(() => of(null)) // Em caso de erro na requisição, retorna null
    );
  }