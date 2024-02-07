 getSeloById(id: number): Observable<Selo> {
    const selo = this.mockSelos.find(s => s.id === id) || null;
    return of(selo);
  }

  updateSeloMock(selo: Selo): Observable<Selo> {
    const index = this.mockSelos.findIndex(s => s.id === selo.id);
    if (index !== -1) {
      this.mockSelos[index] = selo;
    }
    return of(selo);
  }

  createSelo(selo: Selo): Observable<Selo> {
    // Adicione lógica aqui para adicionar um selo ao mock, se necessário
    return of(selo);
  }

  deleteSelo(id: number): Observable<any> {
    this.mockSelos = this.mockSelos.filter(s => s.id !== id);
    return of({ message: "Selo deletado com sucesso!" });
  }