import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { of, Observable } from 'rxjs';
import { Selo } from './models/selo';

@Injectable({
  providedIn: 'root'
})
export class SelosService {
  private apiUrl = 'http://seuapi.com/selos'; 

  private mockSelos: Selo[] = [
    { id: 1, nome: 'Selo Azul', ano: 2020, pais: 'Brasil', descricao: 'Descrição do Selo Azul' },
    { id: 2, nome: 'Selo Vermelho', ano: 2019, pais: 'França', descricao: 'Descrição do Selo Vermelho' },    
  ];

  constructor(private http: HttpClient) { }

  getSelos(): Observable<Selo[]> {
    // Retorna um Observable contendo o array de selos mockados
    return of(this.mockSelos);
  }

  // getSelos(): Observable<Selo[]> {
  //   return this.http.get<Selo[]>(this.apiUrl);
  // }

  getSeloById(id: number): Observable<Selo> {
    return this.http.get<Selo>(`${this.apiUrl}/${id}`);
  }

  createSelo(selo: Selo): Observable<Selo> {
    return this.http.post<Selo>(this.apiUrl, selo);
  }

  updateSelo(selo: Selo): Observable<Selo> {
    return this.http.put<Selo>(`${this.apiUrl}/${selo.id}`, selo);
  }

  deleteSelo(id: number): Observable<any> {
    return this.http.delete(`${this.apiUrl}/${id}`);
  }
}
