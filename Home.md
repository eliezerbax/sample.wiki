 getSelos(): Observable<Selo[]> {
    // Assegura que o tipo retornado da API seja tratado como SeloResponse e mapeia corretamente para Selo[]
    return this.http.get<SeloResponse>(`${this.apiUrl}`).pipe(
      map((response: SeloResponse) => response.data) // Corrige a tipagem e mapeamento
    );
  }
}
