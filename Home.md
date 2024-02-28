 return this.http.get<SeloResponse>(`${this.apiUrl}`).pipe(
      map(response => response.data) // Mapeia a resposta para a propriedade 'data' que contém os selos
    );