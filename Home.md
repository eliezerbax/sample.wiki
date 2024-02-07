 const selo: Selo | null
Type 'Observable<Selo | null>' is not assignable to type 'Observable<Selo>'.
  Type 'Selo | null' is not assignable to type 'Selo'.
    Type 'null' is not assignable to type 'Selo'.ts(2322)

  createSelo(selo: Selo): Observable<Selo> {
    // Adicione lógica aqui para adicionar um selo ao mock, se necessário
    return of(selo);
  }

  deleteSelo(id: number): Observable<any> {
    this.mockSelos = this.mockSelos.filter(s => s.id !== id);
    return of({ message: "Selo deletado com sucesso!" });
  }